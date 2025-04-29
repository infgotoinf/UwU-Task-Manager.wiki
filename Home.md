# UwU Task Manager
## 1. Техническая часть приложения.
### 1.1 Используемые технологии.
Для реализации работы веб-приложения был использован фреймворк [Tauri](https://tauri.app/).
DLL написанная на C++ осуществляет работу с процессами. Использует только стандартные библиотеки:

![Используемые библиотеки](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/libs.png)

API написанный на Rust с помощью libloading использует функции из DLL. Фронтенд приложения написанный на HTML, CSS и Ts преображает полученные данные в читаемый вид.
### 1.2 Интерфейс.
Интерфейс приложения написан на HTML, CSS и TypeScript:

![Интерфейс приложения](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/interface.png)

Данные обновляются асинхронно.
Все кнопки прекрасно работают и принцип из работы описан в [юзер гайде](https://github.com/infgotoinf/UwU-Task-Manager/tree/main).
## 2. Функции DLL и их тестирование.
### 2.1 Вывод информации о процессах.
Функция вывода информации о процессах не принимает никаких аргументов и возвращает const char* с PID, именем, потреблением памяти, нагрузкой на процессор и нагрузкой на графическую карту каждого процесса в формате, который удобно распарсить:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp3.png)

Реализована следующим образом:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp1.png)
![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp2.png)

```std::map<DWORD, double> GetGpuUsagePerProcess() {
    std::map<DWORD, double> gpuUsageMap;
    std::string result;
    std::array<char, 512> buffer;

    std::istringstream stream(result);
    std::string line;
    std::regex regex(R"(pid_(\d+)_.*\|([\d.]+))");

    while (std::getline(stream, line)) {
        std::smatch match;
        if (std::regex_search(line, match, regex)) {
            DWORD pid = std::stoi(match[1].str());
            double usage = std::stod(match[2].str());
            gpuUsageMap[pid] += usage;
        }
    }

    return gpuUsageMap;
}


const char* PrintProcessInfo() {
    DWORD aProcesses[1024], cbNeeded, cProcesses;
    std::string result;

    if (!EnumProcesses(aProcesses, sizeof(aProcesses), &cbNeeded))
        return "";

    cProcesses = cbNeeded / sizeof(DWORD);
    auto gpuUsageMap = GetGpuUsagePerProcess();

    FILETIME idleTime, kernelTime1, userTime1;
    GetSystemTimes(&idleTime, &kernelTime1, &userTime1);

    std::map<DWORD, FILETIME> procKernelTimes1, procUserTimes1;

    for (DWORD i = 0; i < cProcesses; i++) {
        DWORD processID = aProcesses[i];
        if (processID == 0) continue;

        HANDLE hProcess = OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, processID);
        if (!hProcess) continue;

        FILETIME ct, et, kt, ut;
        if (GetProcessTimes(hProcess, &ct, &et, &kt, &ut)) {
            procKernelTimes1[processID] = kt;
            procUserTimes1[processID] = ut;
        }
        CloseHandle(hProcess);
    }

    std::this_thread::sleep_for(std::chrono::seconds(1));

    FILETIME kernelTime2, userTime2;
    GetSystemTimes(&idleTime, &kernelTime2, &userTime2);

    for (DWORD i = 0; i < cProcesses; i++) {
        DWORD processID = aProcesses[i];
        if (processID == 0) continue;

        wchar_t szProcessName[MAX_PATH] = L"<unknown>";
        HANDLE hProcess = OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, processID);
        if (!hProcess) continue;

        HMODULE hMod;
        DWORD cbNeededModule;
        if (EnumProcessModules(hProcess, &hMod, sizeof(hMod), &cbNeededModule)) {
            GetModuleBaseNameW(hProcess, hMod, szProcessName,
                sizeof(szProcessName) / sizeof(wchar_t));
        }

        PROCESS_MEMORY_COUNTERS pmc;
        if (GetProcessMemoryInfo(hProcess, &pmc, sizeof(pmc))) {
            result += std::to_string(floor((float)pmc.WorkingSetSize / 104857.6) / 10);
            result.erase(result.find_last_not_of('0') + 1, std::string::npos);
            result.erase(result.find_last_not_of('.') + 1, std::string::npos);
            result += ":";
        }

        FILETIME ct, et, kt2, ut2;
        if (GetProcessTimes(hProcess, &ct, &et, &kt2, &ut2) &&
            procKernelTimes1.find(processID) != procKernelTimes1.end()) {

            ULONGLONG kernelDiff = (*(ULONGLONG*)&kt2 - *(ULONGLONG*)&procKernelTimes1[processID]);
            ULONGLONG userDiff = (*(ULONGLONG*)&ut2 - *(ULONGLONG*)&procUserTimes1[processID]);
            ULONGLONG procTotal = kernelDiff + userDiff;

            ULONGLONG sysTotal = (*(ULONGLONG*)&kernelTime2 - *(ULONGLONG*)&kernelTime1) +
                (*(ULONGLONG*)&userTime2 - *(ULONGLONG*)&userTime1);
            double cpuUsage = (procTotal * 100.0) / sysTotal;
            result += std::to_string(floor(cpuUsage * 10) / 10);
            result.erase(result.find_last_not_of('0') + 1, std::string::npos);
            result.erase(result.find_last_not_of('.') + 1, std::string::npos);
            result += ":";
        }

        double gpuUsage = gpuUsageMap.count(processID) ? gpuUsageMap[processID] : 0.0;
        result += std::to_string(floor(gpuUsage * 10) / 10);
        result.erase(result.find_last_not_of('0') + 1, std::string::npos);
        result.erase(result.find_last_not_of('.') + 1, std::string::npos);
        result += ":";

        int size = WideCharToMultiByte(CP_UTF8, 0, szProcessName, -1, nullptr, 0, nullptr, nullptr);
        std::string processName;
        if (size > 0) {
            std::vector<char> buffer(size);
            WideCharToMultiByte(CP_UTF8, 0, szProcessName, -1, buffer.data(), size, nullptr, nullptr);
            processName = buffer.data();
        }
        else {
            processName = "<unknown>";
        }

        result += processName + ":" + std::to_string(processID) + ";";
        
        CloseHandle(hProcess);
    }

    char* output = new char[result.size() + 1];
    strcpy_s(output, result.size() + 1, result.c_str());
    return output;
}```

Тест:
[код теста]
Вывод:
[вывод]
### 2.2 Завершение процесса.
Функция завершения процесса реализована тоже как функция DLL, она написана на C++, принимает PID процесса и возвращает True - если он завершён или False - если возникла какая-то ошибка:
[extern C]
Реализована следующим образом:
[код функции]
Тест:
[код теста]
Результат:
[вывод]
(Фотошоп был убит)
##3. Анализ продукта с точки зрения потребителя.
С точки зрения потребителя продукт неудобен в использовании и требует доработки в виде его реализации как полноценного приложения без зависимостей. Продукт не очень удобен для ведения и анализа статистики информации о процессах. Интерфейс сырой, недоделанный, нет тёмной темы. Но продукт своего рода сайт, у чего есть свои плюсы. Он может давать актуальную информацию о процессах асинхронно.