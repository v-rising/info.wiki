Type: WorldLoadStartupTracker


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadStartupTracker
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.RequestSceneLoaded>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._SceneLoadRequestQuery = constant16
		ulong local7 = 0

		System.DateTime now = System.DateTime.Now
		ulong local9 = 0
		this._SystemCreateTime = now

		System.DateTime now2 = System.DateTime.Now
		this._LastStartupLogTime = now2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadStartupTracker
	System.Void OnUpdate()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		System.Boolean isWorldInitialized = _TerrainManager.IsWorldInitialized

		if (isWorldInitialized == False)

		    System.Boolean boolean = base.HasSingleton<ProjectM.GameDataInitializedSingleton>()

		    ProjectM.WorldTypeSingleton singleton = .GetSingleton<ProjectM.WorldTypeSingleton>()
		    ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager
		    ProjectM.WorldType local9 = singleton.WorldType

		    System.Boolean isWorldInitialized2 = _TerrainManager2.IsWorldInitialized

		    if (isWorldInitialized2 == False)
		        ulong local12 = 0

		        System.DateTime now = System.DateTime.Now
		        System.DateTime _LastStartupLogTime = this._LastStartupLogTime

		        System.TimeSpan timeSpan = System.DateTime.op_Subtraction(now, _LastStartupLogTime) //(DateTime d1, DateTime d2)

		        System.Double totalSeconds = .TotalSeconds
		        ulong local19 = 0

		        System.DateTime now2 = System.DateTime.Now
		        System.DateTime _SystemCreateTime = this._SystemCreateTime

		        System.TimeSpan timeSpan2 = System.DateTime.op_Subtraction(now2, _SystemCreateTime) //(DateTime d1, DateTime d2)

		        System.Double totalMinutes = .TotalMinutes

		        System.Int32 int32 = .CalculateEntityCount()
		        System.Object[] local28 = new System.Object[6]

		        if (local28 != 0)

		            if (local28 == 0)
                        goto INSN_1827EA646
                    endif
		        endif
                
		        local28[0] = local28

		        System.String string = .ToString("N1") //(String format)

		        if (string == 0)
                    goto INSN_1827EA444
                endif

		        if (string == 0)
                    goto INSN_1827EA666
                endif

		        INSN_1827EA444:
		        local28[1] = string

		        if (string == 0)
                    goto INSN_1827EA493
                endif

		        if (string == 0)
                    goto INSN_1827EA686
                endif

		        INSN_1827EA493:
		        local28[2] = string
		        ProjectM.Terrain.TerrainManager _TerrainManager3 = this._TerrainManager
		        System.Boolean _ChunkDatabaseInitialized = _TerrainManager3._ChunkDatabaseInitialized

		        if (_ChunkDatabaseInitialized == False)
                    goto INSN_1827EA4FB
                endif

		        if (_ChunkDatabaseInitialized == False)
                    goto INSN_1827EA6A6
                endif

		        INSN_1827EA4FB:
		        local28[3] = _ChunkDatabaseInitialized
		        ProjectM.Terrain.TerrainManager _TerrainManager4 = this._TerrainManager
		        System.Int32 _WaitingForChunksToLoadOnStartupCount = _TerrainManager4._WaitingForChunksToLoadOnStartupCount

		        if (_WaitingForChunksToLoadOnStartupCount == 0)
                    goto INSN_1827EA55C
                endif

		        if (_WaitingForChunksToLoadOnStartupCount == 0)
                    goto INSN_1827EA6C6
                endif

		        INSN_1827EA55C:
		        local28[4] = _WaitingForChunksToLoadOnStartupCount

		        if (_WaitingForChunksToLoadOnStartupCount == 0)
                    goto INSN_1827EA5AB
                endif

		        if (_WaitingForChunksToLoadOnStartupCount == 0)
                    goto INSN_1827EA6E6
                endif

		        INSN_1827EA5AB:
		        local28[5] = _WaitingForChunksToLoadOnStartupCount

		        System.String string2 = System.String.Format("[{0}] Still waiting for world startup after {1} mins. GameDataInitialized: {2} ChunkDatabaseInitialized: {3}, WaitingForChunksToLoadOnStartupCount: {4}, Active RequestSceneLoaded entities: {5}", local28) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        ulong local38 = 0

		        System.DateTime now3 = System.DateTime.Now
		        this._LastStartupLogTime = now3
		    endif
            
		    return
		endif
        
		ulong local41 = 0

		base.Enabled = local41
		return
		throw new System.NullReferenceException()

		INSN_1827EA646:

		INSN_1827EA666:

		INSN_1827EA686:

		INSN_1827EA6A6:

		INSN_1827EA6C6:

		INSN_1827EA6E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadStartupTracker
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadStartupTracker
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldTypeSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldTypeSingleton_10 = constant12
		return
		throw new System.NullReferenceException()


