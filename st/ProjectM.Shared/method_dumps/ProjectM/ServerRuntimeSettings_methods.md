Type: ServerRuntimeSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	System.Boolean ShouldSave()
		System.Boolean local1 = this.StartupState == 4
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	System.Boolean HadLoadFile()
		  = this.
		return 
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.String[] GetSaveFilesInSaveDirectory(System.String serverSavePath)

		System.Boolean boolean = System.IO.Directory.Exists(serverSavePath) //(String path)

		if (boolean != False)
		    ulong local4 = 0

		    System.String[] directories = System.IO.Directory.GetDirectories(serverSavePath, "*", local4) //(String path, String searchPattern, SearchOption searchOption)
		    return directories
		endif
        
		return Empty



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.Collections.Generic.List`1<ProjectM.SaveFileData> GetServersWithSaves()
		System.Collections.Generic.List`1<ProjectM.SaveFileData> list = new System.Collections.Generic.List`1<ProjectM.SaveFileData>()

		list..ctor()
		ulong local2 = 0

		System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.Boolean boolean = System.IO.Directory.Exists(standardSaveRoot) //(String path)

		if (boolean != False)

		    System.String[] directories = System.IO.Directory.GetDirectories(standardSaveRoot) //(String path)
		    ulong local8 = 0
		    ulong local9 = 0
		    System.Int32 length = directories.Length

		    if (local8 < length)
		        System.String string = directories[local9]
		        System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		        fileInfo..ctor(string) //(String fileName)

		        System.Boolean boolean2 = ProjectM.ServerRuntimeSettings.TryFindMostRecentSave()

		        if (boolean2 != False)

		            System.String name = fileInfo.Name

		            System.String string2 = name.Replace("_", " ") //(String oldValue, String newValue)

		            System.DateTime lastWriteTime = System.IO.Directory.GetLastWriteTime()

		            System.String string3 = System.IO.Path.Combine(string, "ServerHostSettings") //(String path1, String path2)

		            System.String string4 = System.IO.Path.Combine(string, "ServerGameSettings") //(String path1, String path2)

		            System.String string5 = System.IO.Path.Combine(string, "SessionId.json") //(String path1, String path2)
		            ProjectM.ServerHostSettings serverHostSettings = new ProjectM.ServerHostSettings()

		            serverHostSettings..ctor()

		            System.String string6 = System.String.Concat(string3, ".json") //(String str0, String str1)

		            System.Boolean boolean3 = System.IO.File.Exists(string6) //(String path)

		            if (boolean3 != False)
		                ulong local33 = 0
		                ulong local35 = 0

		                serverHostSettings.TryLoadJsonFile(string3, local35, local33) //(String path, Boolean logWarning, Boolean defaultSettings)
		            endif
                    
		            ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		            serverGameSettings..ctor()

		            System.String string7 = System.String.Concat(string4, ".json") //(String str0, String str1)

		            System.Boolean boolean4 = System.IO.File.Exists(string7) //(String path)

		            if (boolean4 == False)
                        goto INSN_180BC573D
                    endif
		            ulong local42 = 0
		            ulong local44 = 0

		            serverGameSettings.TryLoadJsonFile(string4, local44, local42) //(String path, Boolean logWarning, Boolean defaultSettings)

		            INSN_180BC573D:

		            System.Boolean boolean5 = System.IO.File.Exists(string5) //(String path)

		            if (boolean5 == False)
                        goto INSN_180BC577A
                    endif

		            System.String[] stringArray = System.IO.File.ReadAllLines(string5) //(String path)
		            System.Int32 length2 = stringArray.Length

		            if (length2 == 0)
                        goto INSN_180BC577A
                    endif
		            System.String local50 = stringArray[0]

		            INSN_180BC577A:
		            ProjectM.SaveFileData saveFileData = new ProjectM.SaveFileData()

		            saveFileData..ctor()
		            saveFileData.Path = string
		            saveFileData.Name = string2
		            saveFileData.HostSettings = serverHostSettings
		            saveFileData.Time = lastWriteTime
		            saveFileData.GameSettings = serverGameSettings
		            saveFileData.SessionId = local50

		            list.Add(saveFileData) //(T item)
		            local9 += 1
		        endif
                
		        local9 += 1
		    endif
            
		    return list
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.String GetCombinedFullSavePath(System.String saveName)
		ulong local1 = 0

		System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.String string = System.IO.Path.Combine(standardSaveRoot, saveName) //(String path1, String path2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.String GetCombinedFullSavePath(System.String saveDirectoryPath, System.String saveName)

		System.String string = System.IO.Path.Combine(saveDirectoryPath, saveName) //(String path1, String path2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.Boolean TryFindMostRecentSave(System.String saveDirectoryPath, System.String& mostRecentSave)
		ulong local2 = 0
		mostRecentSave. = local2

		System.Boolean boolean = System.IO.Directory.Exists(saveDirectoryPath) //(String path)

		if (boolean != False)
		    ulong local7 = 0

		    System.String[] directories = System.IO.Directory.GetDirectories(saveDirectoryPath, "*", local7) //(String path, String searchPattern, SearchOption searchOption)
		    System.DateTime minValue = System.DateTime.MinValue
		    System.Int32 length = directories.Length

		    if (local2 < length)
		        System.String local12 = directories[]

		        System.DateTime lastWriteTime = System.IO.File.GetLastWriteTime(local12) //(String path)

		        System.Boolean boolean2 = System.DateTime.op_LessThan(minValue, lastWriteTime) //(DateTime t1, DateTime t2)

		        if (boolean2 != False)
		            System.String local16 = directories[]

		            System.String fullPath = System.IO.Path.GetFullPath(local16) //(String path)
		            mostRecentSave. = fullPath
		        endif
                
		        local2 += 1
		    endif
            
		    return length
		endif
        

		System.String string = System.String.Concat("Unable to find SaveDirectory: ", saveDirectoryPath, " (Probably first time starting with this configuration)") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		ulong local21 = 0
		return local21
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.Boolean TryFindMostRecentAutoSave(System.String saveDirectoryPath, System.Int32& autoSaveIndex)
		ulong local2 = 0

		System.Boolean boolean = System.IO.Directory.Exists(saveDirectoryPath) //(String path)

		if (boolean != False)
		    ulong local6 = 0

		    System.String[] directories = System.IO.Directory.GetDirectories(saveDirectoryPath, "AutoSave_*", local6) //(String path, String searchPattern, SearchOption searchOption)
		    System.DateTime minValue = System.DateTime.MinValue
		    System.Int32 length = directories.Length

		    if (local2 < length)
		        System.String string = directories[local2]
		        System.IO.DirectoryInfo directoryInfo = new System.IO.DirectoryInfo()

		        directoryInfo..ctor(string) //(String path)

		        System.DateTime lastWriteTime = directoryInfo.LastWriteTime

		        System.Boolean boolean2 = System.DateTime.op_LessThan(minValue, lastWriteTime) //(DateTime t1, DateTime t2)

		        if (boolean2 != False)

		            System.String name = directoryInfo.Name

		            System.String string2 = name.Replace("AutoSave_", "") //(String oldValue, String newValue)

		            System.Boolean boolean3 = System.Int32.TryParse(string2, local2) //(String s, Int32& result)

		            if (boolean3 != False)
		                autoSaveIndex.m_value = local2
		            endif
                    
		            local2 += 1
		        endif
                
		        System.Boolean local22 = constant32 != 0xFFFFFFFFFFFFFFFF
		        return local22
		    endif
            
		    ulong local23 = 0
		    return local23
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.Void CleanupAutoSaves(System.String saveDirectoryPath, System.Int32 autoSaveCount)
		ulong local3 = 0

		System.Boolean boolean = System.IO.Directory.Exists(saveDirectoryPath) //(String path)

		if (boolean != False)

		    System.String[] files = System.IO.Directory.GetFiles(saveDirectoryPath, "AutoSave_*.save") //(String path, String searchPattern)

		    if (files.Length > autoSaveCount)
		        System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>>()

		        list..ctor()
		        System.Int32 length = files.Length

		        if (local3 < length)
		            System.String string = files[local3]

		            System.DateTime lastWriteTime = System.IO.File.GetLastWriteTime(string) //(String path)
		            ulong local13 = 0
		            System.String string2 = files[local3]

		            ..ctor(string2, lastWriteTime) //(TKey key, TValue value)

		            list.Add(local13) //(T item)
		            local3 += 1
		        endif
                
		        System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> <>9__23_0 = ProjectM.ServerRuntimeSettings/<>c.<>9__23_0

		        if (<>9__23_0 != 0)
                    goto INSN_180BC4D7C
                endif
		        ProjectM.ServerRuntimeSettings/<>c <>c = ProjectM.ServerRuntimeSettings/<>c.<>9
		        System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> comparison = new System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>>()

		        comparison..ctor(<>c, {'<CleanupAutoSaves>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.ServerRuntimeSettings/<>c.<>9 = comparison

		        INSN_180BC4D7C:

		        list.Sort(comparison) //(Comparison`1 comparison)

		        if (autoSaveCount >= )
                    goto INSN_180BC4EE7
                endif
		        ulong local18 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = list._items
		        autoSaveCount += 2
		        autoSaveCount += autoSaveCount
		        ulong local20 = 0

		        System.IO.File.Delete()
		        ulong local21 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        local20 += local20

		        System.String string3 = <>c.ToString()
		        ulong local24 = 0

		        System.String string4 = System.String.Concat()

		        UnityEngine.Debug.LogError(string4) //(Object message)
		        autoSaveCount += 1
		    endif
            
		    ulong local28 = 0

		    System.String[] directories = System.IO.Directory.GetDirectories(saveDirectoryPath, "AutoSave_*", local28) //(String path, String searchPattern, SearchOption searchOption)

		    if (directories.Length <= autoSaveCount)
                goto INSN_180BC51BF
            endif
		    System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> list2 = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>>()

		    list2..ctor()
		    System.Int32 length2 = directories.Length

		    if (local3 >= length2)
                goto INSN_180BC4FBE
            endif
		    System.String string5 = directories[local3]

		    System.DateTime lastWriteTime2 = System.IO.Directory.GetLastWriteTime(string5) //(String path)
		    ulong local35 = 0
		    System.String string6 = directories[local3]

		    ..ctor(string6, lastWriteTime2) //(TKey key, TValue value)

		    list2.Add(local35) //(T item)
		    local3 += 1

		    INSN_180BC4FBE:
		    System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> <>9__23_1 = ProjectM.ServerRuntimeSettings/<>c.<>9__23_1

		    if (<>9__23_1 != 0)
                goto INSN_180BC505F
            endif
		    ProjectM.ServerRuntimeSettings/<>c <>c2 = ProjectM.ServerRuntimeSettings/<>c.<>9
		    System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>> comparison2 = new System.Comparison`1<System.Collections.Generic.KeyValuePair`2<System.String,System.DateTime>>()

		    comparison2..ctor(<>c2, {'<CleanupAutoSaves>b__23_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.ServerRuntimeSettings/<>c.<>9 = comparison2

		    INSN_180BC505F:

		    list2.Sort(comparison2) //(Comparison`1 comparison)

		    if (autoSaveCount >= )
                goto INSN_180BC51BF
            endif
		    ulong local40 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = list2._items
		    autoSaveCount += 2
		    autoSaveCount += autoSaveCount
		    System.Int64 local43 = 1

		    System.IO.Directory.Delete()
		    ulong local44 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local43 += local43

		    System.String string7 = <>c2.ToString()
		    ulong local47 = 0

		    System.String string8 = System.String.Concat("Failed to clean up V2 autosave ", local35, ". Exception: ", string7) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.LogError(string8) //(Object message)
		    autoSaveCount += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerRuntimeSettings
	static System.String GetStandardSaveRoot()
		ulong local0 = 0

		System.String persistentDataPath = ProjectM.StunApplication.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "Saves") //(String path1, String path2)
		ulong local4 = 0

		ProjectM.PersistenceVersion orLoadPersistenceVersion = GameVersionUtils.GetOrLoadPersistenceVersion()

		System.String string2 = System.String.Format("v{0}", orLoadPersistenceVersion) //(String format, Object arg0)

		System.String string3 = System.IO.Path.Combine(string, string2) //(String path1, String path2)
		return string3


