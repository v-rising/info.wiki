Type: TriggerPersistenceSaveSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()

		base.RequireSingletonForUpdate<ProjectM.ServerRuntimeSettings>()
		this._LastSaveTime = 0xBFF0000000000000
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.SavePersistentDataEvent>()

		if (boolean == False)

		    ProjectM.ServerRuntimeSettings singleton = this.GetSingleton<ProjectM.ServerRuntimeSettings>()
		    this. = constant13
		    this. = 
		    this. = constant13
		    this. = 
		    this. = constant13
		    this. = 
		    this. = constant13
		    this. = 

		    if (boolean == False)
		        this. = constant13
		        this.m_StatePtr = 
		        ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		        System.Boolean isWorldInitialized = _TerrainManager.IsWorldInitialized

		        if (isWorldInitialized == False)
                    goto INSN_184783DAD
                endif

		        System.Boolean successfulStartup = _TerrainManager.SuccessfulStartup

		        if (successfulStartup == False)
                    goto INSN_184783DAD
                endif

		        if (successfulStartup != False)
                    goto INSN_184783B53
                endif

		        Unity.Core.TimeData time = base.Time
		        this._LastSaveTime = constant18

		        INSN_184783B53:

		        if (this._SaveInitialized != local1)
                    goto INSN_184783B8E
                endif
		        ulong local11 = 0
		        this._SaveInitialized = True

		        System.String string = .ToString()

		        System.Boolean boolean2 = ProjectM.ServerRuntimeSettings.TryFindMostRecentAutoSave(string, local11) //(String saveDirectoryPath, Int32& autoSaveIndex)

		        if (boolean2 != False)
                    goto INSN_184783B83
                endif
		        this._SaveCounter = local1

		        INSN_184783B83:
		        boolean2 += 1
		        this._SaveCounter = boolean2

		        INSN_184783B8E:
		        System.Int64 local16 = 287

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
                    goto INSN_184783DC0
                endif

		        Unity.Core.TimeData time2 = base.Time
		        ulong local19 = 0

		        System.Boolean boolean3 = this.ShouldSave()

		        if (boolean3 == False)
                    goto INSN_184783DAD
                endif
		          = local19.
		        System.Int32 128 = 128
		        boolean3. = constant23
		        boolean3. = 
		        boolean3. = constant23
		        boolean3. = 
		        boolean3. = constant23
		        boolean3. = 
		        boolean3. = constant23
		        boolean3. = 

		        if (boolean3 != False)
                    goto INSN_184783C00
                endif
		        boolean3.m_value = constant23
		        boolean3. = 
		        ulong local21 = 0

		        System.String string2 = .ToString()

		        ProjectM.ServerRuntimeSettings.CleanupAutoSaves(string2, local21) //(String saveDirectoryPath, Int32 autoSaveCount)
		        System.Int32 _SaveCounter = this._SaveCounter
		        System.Int32 local25 = _SaveCounter + 1
		        this._SaveCounter = local25

		        System.String string3 = System.String.Format("Triggering AutoSave {0}!", local26) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string3) //(Object message)

		        System.String string4 = System.String.Format("AutoSave_{0}", string3) //(String format, Object arg0)

		        Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit("AutoSave_{0}") //(String b)
		        System.Int32 2 = 2
		          = fixedString128.
		        System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		        System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014

		        this.TriggerSave()

		        INSN_184783DAD:
		    endif
            
		    return

		    INSN_184783DC0:

		    UnityEngine.Debug.Log("QuickSave triggered. Saving!") //(Object message)

		    Unity.Collections.FixedString128 fixedString1282 = Unity.Collections.FixedString128.op_Implicit("QuickSave triggered. Saving!") //(String b)
		      = fixedString1282.
		    System.Byte byte00144 = fixedString1282.bytes.offset0016.byte0014
		    System.Byte byte00145 = fixedString1282.bytes.offset0032.byte0014
		    System.Byte byte00146 = fixedString1282.bytes.offset0048.byte0014
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void TriggerAutoSave(ProjectM.ServerRuntimeSettings saveConfig)

		System.String string = .ToString()
		  = saveConfig.

		ProjectM.ServerRuntimeSettings.CleanupAutoSaves()
		System.Int32 _SaveCounter = this._SaveCounter
		System.Int32 local7 = _SaveCounter + 1
		this._SaveCounter = local7

		System.String string2 = System.String.Format("Triggering AutoSave {0}!", local7) //(String format, Object arg0)

		UnityEngine.Debug.Log(string2) //(Object message)

		System.String string3 = System.String.Format("AutoSave_{0}", string2) //(String format, Object arg0)

		Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		System.Int32 2 = 2
		  = fixedString128.
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		this.TriggerSave()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void TriggerSave(ProjectM.SaveReason reason, Unity.Collections.FixedString128 saveName)
		System.Int32 local3 = reason.value__

		Unity.Core.TimeData time = base.Time
		this._LastSaveTime = constant6

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString128.op_Implicit()
		  = fixedString512.

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local10 = 1
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SavePersistentDataEvent>()
		local11[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local11) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		if (local11.Length == 0)

		    .SetComponentData<ProjectM.SavePersistentDataEvent>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TriggerPersistenceSaveSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_31 = constant12
		return
		throw new System.NullReferenceException()


