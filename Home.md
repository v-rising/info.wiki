# dumps-and-info
We had to name some on these short due to path length issues.

```mermaid
graph LR
A[Repo Root]
A --> B[ST] --> B1[Server Metadata Dump]
A --> C[CT] --> C1[Client Metadata Dump]
A --> D[VD] --> D1[Various Dumps]
A --> E[AD] --> E1[Asset Dumps]
```


This is a public wiki but ya probably should just clone this wiki ;)



Cpp2IL-2022.0.5-Windows.exe --analysis-level=4 --game-path="C:\Program Files (x86)\Steam\steamapps\common\VRising" --exe-name="Vrising" --analyze-all --parallel

Cpp2IL-2022.0.5-Windows.exe --analysis-level=4 --game-path="C:\Program Files (x86)\Steam\steamapps\common\VRising\VRising_Server" --exe-name="VrisingServer" --analyze-all --parallel

AssetStudio.net5.v0.16.40 -> load folder -> filter assets monobehavior -> export