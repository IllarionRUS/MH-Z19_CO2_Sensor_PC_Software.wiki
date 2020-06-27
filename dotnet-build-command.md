**cd C:\Repositories\C#\MH-Z19_CO2_Sensor_PC_Software\MH-Z19AppCore**
Путь для перехода в командной строке

**dotnet publish**
Создает минимальную сборку, для работы программы требуется установленный Net Core (3.1).

**dotnet publish -r win-x64**
Сборка под Windows x64 платформу 

**dotnet publish -c debug -r ubuntu.16.04-x64**
Сборка под Линукс не поддерживается т.к. в проекте используется WindowsForms в настоящее время не поддерживаемый Линуксом.