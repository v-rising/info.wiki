Type: CompatibilityCLI


	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static System.Void CheckIfCheckCompatibility(System.Boolean& exitApplication)
		ulong local2 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.Int32 int32 = System.Array.IndexOf<System.String>()

		if (int32 != -1)
		    int32 += 1
		    System.String string = commandLineArgs[int32]

		    ProjectM.CompatibilityCLI.CheckVersionCompatibility(string) //(String targetValidationPath)

		    if (constant10 != 0)
		    else
		        ulong local7 = 0
		    endif
            

		    System.String string2 = System.String.Concat("CompatibilityCheck failed ", local7) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static System.Void CheckVersionCompatibility(System.String targetValidationPath)
		ulong local1 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		System.String string = System.IO.Path.Combine(dataPath, "..\Compatibility\PersistenceCompatibilityData") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)

		    ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData = ProjectM.Compatibility.PersistenceCompatibility.LoadHeader(string) //(String targetPath)

		    System.String string2 = System.String.Concat("Compatibility Check Requested against target '", targetValidationPath) //(String str0, String str1)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    System.Boolean boolean2 = System.IO.File.Exists(targetValidationPath) //(String path)

		    if (boolean2 == False)
                goto INSN_184A1A191
            endif

		    ProjectM.Compatibility.PersistenceCompatibilityData persistenceCompatibilityData2 = ProjectM.Compatibility.PersistenceCompatibility.LoadHeader(targetValidationPath) //(String targetPath)

		    System.Boolean boolean3 = ProjectM.CompatibilityCLI.CheckVersionCompatibility()

		    if (boolean3 == False)

		        UnityEngine.Debug.LogError(local2) //(Object message)
		        return
		    endif
            

		    UnityEngine.Debug.Log(local2) //(Object message)
		    return
		endif
        

		System.String string3 = System.String.Concat("Local validation file '", string, "' didn't exist") //(String str0, String str1, String str2)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string3) //(String message)

		INSN_184A1A191:

		System.String string4 = System.String.Concat()
		System.ArgumentException argumentException2 = new System.ArgumentException()

		argumentException2..ctor(string4) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static System.Boolean CheckVersionCompatibility(ProjectM.Compatibility.PersistenceCompatibilityData localValidation, ProjectM.Compatibility.PersistenceCompatibilityData targetValidation, System.String& resultStr)
		. = 18446744073709551614
		ulong local3 = 0

		if (localValidation != 0)

		    if (targetValidation != 0)
		        ProjectM.Compatibility.PersistenceCompatibilityChecker persistenceCompatibilityChecker = new ProjectM.Compatibility.PersistenceCompatibilityChecker()

		        persistenceCompatibilityChecker..ctor()

		        localValidation.CanLoadSaveFrom(targetValidation, persistenceCompatibilityChecker) //(PersistenceCompatibilityData previousVersion, PersistenceCompatibilityChecker checker)
		        ProjectM.Compatibility.PersistenceCompatibilityResult _Result = persistenceCompatibilityChecker._Result

		        System.Boolean isCompatible = _Result.IsCompatible

		        if (isCompatible == False)
		            System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		            stringBuilder..ctor()
		            System.Collections.Generic.List`1<System.String> issues = _Result.Issues
		            System.Int32 _size = issues._size

		            System.String string = System.String.Format("CompatibilityCheck Error - {0} Compatibility Issues:", _size) //(String format, Object arg0)

		            System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		            System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine("") //(String value)
		            System.Collections.Generic.List`1<System.String> issues2 = _Result.Issues

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean != False)

		                System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(local3) //(String value)
		            endif
                    

		            .Dispose()

		            if (local27 != 0)
                        goto INSN_184A19F18
                    endif

		            System.String string2 = stringBuilder.ToString()
		            ulong local29 = 0
		            return local29
		        endif
                
		        resultStr. = "CompatibilityCheck Success - Persistence is compatible from target version to local version"
		    endif
            
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("CheckCompatibility - Local validation == null") //(String message)
		endif
        
		System.ArgumentException argumentException2 = new System.ArgumentException()

		argumentException2..ctor("CheckCompatibility - Target validation == null") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static System.Void CheckIfGenerateCompatibility(System.Boolean& exitApplication)
		ulong local2 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.Int32 int32 = System.Array.IndexOf<System.String>()

		if (int32 != -1)
		    ProjectM.ApplicationType _ApplicationType = GameVersionUtils._ApplicationType
		    ulong local6 = 0

		    System.String dataPath = UnityEngine.Application.dataPath

		    System.String string = System.IO.Path.Combine(dataPath, "..\Compatibility") //(String path1, String path2)
		    System.Int32 local12 = _ApplicationType.value__

		    ProjectM.CompatibilityCLI.GenerateVersionCompatibility()

		    UnityEngine.Debug.Log("GenerateCompatibility Succeeded") //(Object message)

		    if (constant42 != 0)
		    else
		        ulong local14 = 0
		    endif
            

		    System.String string2 = System.String.Concat("GenerateCompatibility failed ", local14) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static System.Void GenerateVersionCompatibility(System.String outputFolderPath, ProjectM.ApplicationType applicationType, ProjectM.PrefabConversionMethod conversionMethod)
		. = 18446744073709551614
		System.Int32 local3 = conversionMethod.value__
		System.Int32 local4 = applicationType.value__
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		System.Int64 local9 = 1

		Unity.Entities.World world = ProjectM.CompatibilityCLI.CreateServerWorld(gameBootstrap, local9, local9) //(GameBootstrap gameBootstrap, Boolean forceUseSubScenes, Boolean keepLoadedDataAfterLoad)
		ulong local11 = 0

		System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.String string = System.IO.Path.Combine(standardSaveRoot, "Server01") //(String path1, String path2)

		ProjectM.ServerRuntimeSettings serverRuntimeSettings = ProjectM.ServerWorldManager.CreateSaveConfiguration()
		System.Int64 local27 = 8
		  = serverRuntimeSettings.

		Unity.Entities.EntityManager entityManager = world.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		if (world == 0)

		    System.Boolean boolean = .AddComponentData<ProjectM.ServerRuntimeSettings>()
		    ulong local40 = 0

		    System.DateTime now = System.DateTime.Now

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		    ulong local46 = 0

		    System.DateTime now2 = System.DateTime.Now

		    System.TimeSpan timeSpan = System.DateTime.op_Subtraction(now2, now) //(DateTime d1, DateTime d2)

		    System.Double totalMinutes = .TotalMinutes

		    world.Update()

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 == False)
                goto INSN_184A1AC30
            endif

		    ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		    System.Boolean isWorldInitialized = existingSystem.IsWorldInitialized

		    if (isWorldInitialized == False)
                goto INSN_184A1AC30
            endif
		    ulong local57 = 0

		    System.DateTime now3 = System.DateTime.Now

		    System.TimeSpan timeSpan2 = System.DateTime.op_Subtraction(now3, now) //(DateTime d1, DateTime d2)

		    System.Double totalMinutes2 = .TotalMinutes

		    System.String string2 = System.String.Format("Initialized Server World After {0:N2} minutes", timeSpan2) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    System.Boolean boolean3 = System.IO.Directory.Exists(outputFolderPath) //(String path)

		    if (boolean3 != False)
                goto INSN_184A1AD8C
            endif

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(outputFolderPath) //(String path)

		    INSN_184A1AD8C:

		    System.String string3 = System.IO.Path.Combine(outputFolderPath, "PersistenceCompatibilityData") //(String path1, String path2)

		    System.Boolean boolean4 = ProjectM.Compatibility.PersistenceCompatibility.TryCreateHeader()

		    if (boolean4 == False)
                goto INSN_184A1AE9D
            endif
		    local6 += 1

		    .Dispose()

		    if (constant81 != 0)
                goto INSN_184A1AF33
            endif

		    if (local6 == 0)
                goto INSN_184A1AE42
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 294)
                goto INSN_184A1AE42
            endif

		    INSN_184A1AE42:

		    Unity.Entities.ScriptBehaviourUpdateOrder.RemoveWorldFromCurrentPlayerLoop(world) //(World world)

		    world.Dispose()

		    if (constant88 != 0)
                goto INSN_184A1AF43
            endif
		    return

		    INSN_184A1AE9D:
		    System.Exception exception = new System.Exception()

		    exception..ctor("Failed to create persistence validation header") //(String message)
		    throw new System.NullReferenceException()
		    System.Exception exception2 = new System.Exception()

		    exception2..ctor("Setting up server test world took more than 10 minutes. Returning failure.") //(String message)

		    INSN_184A1AF33:
		    throw new System.NullReferenceException()

		    INSN_184A1AF43:



	Generated Pseudocode:

	Declaring Type: ProjectM.CompatibilityCLI
	static Unity.Entities.World CreateServerWorld(ProjectM.GameBootstrap gameBootstrap, System.Boolean forceUseSubScenes, System.Boolean keepLoadedDataAfterLoad)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		ulong local6 = 0

		System.Type[] sceneSystemTypes = ProjectM.WorldConfigUtilities.GetSceneSystemTypes()

		list.AddRange(sceneSystemTypes) //(IEnumerable`1 collection)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		list.Add(typeFromHandle) //(T item)
		ulong local10 = 0

		System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/PersistenceTestingSystemAttribute>(local10) //(Boolean cacheResult)

		list.AddRange(typesWithAttribute) //(IEnumerable`1 collection)
		Unity.Entities.World world = new Unity.Entities.World()

		world..ctor("PersistenceTest", 9) //(String name, WorldFlags flags)

		System.Type[] typeArray = list.ToArray()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'InitializationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SimulationSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		ProjectM.CustomWorldSpawning.AddSystemsToWorld(world, 0x80000000, typeArray, typeFromHandle2, typeFromHandle3, local3, local3) //(World world, WorldType worldType, Type[] systemTypes, Type initializationSystemGroupType, Type simulationSystemGroupType, Type presentationSystemGroupType, CustomWorld customWorld)

		ProjectM.GameDataSubSceneSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSubSceneSystem>()
		ulong local21 = 0

		ProjectM.GameDataBootstrap gameDataBootstrap = gameBootstrap.GetGameDataBootstrap(local21) //(Boolean displayDialogOnError)
		ProjectM.Terrain.WorldBehaviour terrainOwner = gameBootstrap.TerrainOwner
		ProjectM.GameDataSettings gameDataSettings = new ProjectM.GameDataSettings()

		gameDataSettings..ctor()
		ulong local27 = 0
		System.String localPath = ProjectM.GameDataSettings.LocalPath

		gameDataSettings.LoadFromFile(localPath, local27) //(String filePath, Boolean logIfFileDoesntExist)

		if ( != local3)

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'KeepDataAfterPersistenceTestSingleton' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    local31[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local31) //(ComponentType[] types)
		else
		endif
        

		if ( != local3)
            goto INSN_184A1A63B
        endif
		System.Boolean local41 = gameDataSettings.ConversionMethod == local3

		INSN_184A1A63B:

		terrainOwner.SetupTerrain()

		if (local41 == False)
            goto INSN_184A1A76F
        endif
		System.Collections.Generic.List`1<Unity.Scenes.SubScene> gameDataSubScenes = gameDataBootstrap.GameDataSubScenes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184A1A6FE
        endif

		existingSystem.LoadGameDataSubSceneAsync()

		INSN_184A1A6FE:
		local3 += 1
		ulong local48 = 0

		.Dispose()

		if (terrainOwner != 0)
            goto INSN_184A1A846
        endif

		if (local3 == 0)
            goto INSN_184A1A76F
        endif
		System.Int32 -1 = 4294967295

		if ( == 347)
            goto INSN_184A1A804
        endif

		INSN_184A1A76F:
		ulong local49 = 0

		..ctor(local39) //(T value)

		gameDataBootstrap.CopyConvertedPrefabsIntoTargetWorld()

		ProjectM.PrefabInitializationGroup existingSystem2 = world.GetExistingSystem<ProjectM.PrefabInitializationGroup>()

		existingSystem2.Update()

		INSN_184A1A804:

		Unity.Entities.ScriptBehaviourUpdateOrder.AddWorldToCurrentPlayerLoop(world) //(World world)
		return world
		throw new System.NullReferenceException()

		INSN_184A1A846:


