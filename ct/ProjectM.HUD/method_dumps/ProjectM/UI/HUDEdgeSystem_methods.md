Type: HUDEdgeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.Terrain.TerrainManager existingSystem4 = world4.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem4
		ulong local13 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local14 = 0
		this._Elements = local13

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local14
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)

		    if (this._CachedIcons == local2)
		          = uIComponents.
		          = uIComponents.
		        StunShared.UI.UI_Cache`1<ScreenEdgeIconEntry> uI_Cache = new StunShared.UI.UI_Cache`1<ScreenEdgeIconEntry>()

		        uI_Cache..ctor()
		        this._CachedIcons = uI_Cache
		    endif
            
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem2.LocalUser
		    Unity.Entities.Entity controlledEntity = _UIDataSystem2.LocalUser.ControlledEntity
		    Unity.Mathematics.float3 characterPosition = _UIDataSystem2.LocalUser.CharacterPosition
		      = _UIDataSystem2.
		    System.Single single = _UIDataSystem2.LocalUser.ControlledPosition.y
		      = _UIDataSystem2.
		      = _UIDataSystem2.
		      = _UIDataSystem2.

		    System.Boolean hasLocalUser = .HasLocalUser

		    if (hasLocalUser == False)
                goto INSN_182B90D0D
            endif

		    System.Boolean hasLocalCharacter = .HasLocalCharacter

		    if (hasLocalCharacter == False)
                goto INSN_182B90D0D
            endif
		    ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		    Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		    ProjectM.UI.BuffBarParent buffBarParent = uIComponents.BuffBarParent

		    System.Single scaleFactor = buffBarParent.scaleFactor
		    ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas2 = _TerrainManager._TerrainChunkMetadatas

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    System.Boolean boolean2 = .TryGetValue(terrainChunk, local2) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_182B90D0D
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    System.Byte byte0124 = componentData.ChunkName.bytes.byte0124
		    System.Int64 local49 = 1

		    .Clear()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		    ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		    Unity.Collections.NativeList`1<ScreenEdgeIconEntry/Data> _Elements = this._Elements

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>PullScreenEdgeIconData_entityQuery = this.<>PullScreenEdgeIconData_entityQuery
		    ulong local65 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_182B90B17
            endif
		     += 8

		    INSN_182B90B17:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>PullScreenEdgeIconData_profilerMarker = this.<>PullScreenEdgeIconData_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData>()
		    ulong local70 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local2 != 0)
                goto INSN_182B90D36
            endif

		    .WriteToDisplayClass()

		    .StartUpdate()
		    ulong local73 = 0

		    UnityEngine.Camera main = UnityEngine.Camera.main
		    ulong local76 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(main, local76) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_182B90CF8
            endif

		    UnityEngine.GameObject gameObject = main.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf == False)
                goto INSN_182B90CF8
            endif

		    System.Int32 length = gameObject.Length

		    if (length <= 0)
                goto INSN_182B90CF8
            endif

		    T item = .Item

		    ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		    System.Boolean boolean4 = .TryGet<ProjectM.ScreenEdgeIconDataComponent>(local1, local2) //(PrefabGUID prefabGUID, T& component)

		    if (boolean4 == False)
                goto INSN_182B90CDE
            endif
		    ulong local88 = 0

		    System.Boolean element = .GetElement(local2, local88) //(T& element, Int32 index)

		    local2.SetData()

		    INSN_182B90CDE:
		    local70 += 1

		    System.Int32 length2 = local2.Length

		    INSN_182B90CF8:

		    local2.EndUpdate()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_182B90D36:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	static Unity.Mathematics.float3 GetTilePositionWithHeight(Unity.Physics.CollisionWorld& collisionWorld, Unity.Mathematics.float2 tileWorldPosition)

		Unity.Mathematics.float3 positionWithHeight = ProjectM.Tiles.TileUtility.GetPositionWithHeight()
		System.Single single = positionWithHeight.z
		collisionWorld. = single
		return collisionWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Boolean TryGetPlayerChunk(Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> terrainChunkMetadatas, Unity.Mathematics.float3 localUserPosition, ProjectM.Terrain.WorldZone& zoneType)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = terrainChunkMetadatas.TryGetValue()

		if (boolean == False)
		else

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    zoneType.value__ = 0
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		if (constant7 == 0)
		endif
        
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScreenEdgeIcon>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>PullScreenEdgeIconData_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PullScreenEdgeIconData", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PullScreenEdgeIconData_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPullScreenEdgeIconData_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScreenEdgeIcon>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem
	static System.Void Initialize$<>c__DisplayClass_PullScreenEdgeIconData_RunWithoutJobSystem_00000D86$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


