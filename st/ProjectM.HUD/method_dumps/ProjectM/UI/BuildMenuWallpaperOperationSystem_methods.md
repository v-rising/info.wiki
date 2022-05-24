Type: BuildMenuWallpaperOperationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3
		ulong local10 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world4 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem4 = world4.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant25

		base.RequireSingletonForUpdate<ProjectM.Network.LocalCharacter>()

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()
		Unity.Entities.EntityQuery _OperationQuery = this._OperationQuery

		base.RequireForUpdate(_OperationQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		ulong local4 = 0

		_InputSystem.AddInputContext(this, world, local4) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnUpdate()
		ulong local4 = 0
		ulong local5 = 0
		ulong local10 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 == False)
                goto INSN_180ED5110
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>()

		    if (boolean3 == False)
                goto INSN_180ED5109
            endif

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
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

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.HybridCameraData componentData2 = .GetComponentData<ProjectM.HybridCameraData>()
		      = componentData2.
		      = componentData2.
		      = componentData2.
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    System.Single single = mousePosition.z

		    [instruction error - managed method being called is null]
		      = single.

		    ProjectM.Shared.Mathematics.Ray ray = .ScreenPointToRay()
		    System.Int64 local48 = 4
		    System.UInt32 local49 = local48 - 1

		    ..ctor()

		    ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		    System.Int64 local63 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (entityManager2 != 0)
                goto INSN_180ED5123
            endif

		    if (local63 != 0)
		        System.UInt32 local65 = local63 - 1
		    endif
            

		    .WriteToDisplayClass()

		    .Dispose()

		    if (entityManager2 != 0)
                goto INSN_180ED512E
            endif
		else
		    ulong local68 = 0

		    [instruction error - managed method being called is null]

		    INSN_180ED5109:
		    ulong local69 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_180ED5123:

		INSN_180ED512E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Boolean ShouldUpdateSequences(ProjectM.UI.BuildMenuWallpaperOperationSequenceData& sequenceData, ProjectM.UI.BuildMenuWallpaperOperation& operation)
		System.Boolean local3 = operation.Issues == 0
		Unity.Entities.Entity currentPreviewedEntity = operation.CurrentPreviewedEntity

		[instruction error - managed method being called is null]

		if ( == 0)
		    ProjectM.WallpaperOrientation orientation = sequenceData.Orientation

		    if (operation.OverriddenOrientation == orientation)
		        System.Boolean local7 = local3 != sequenceData.IsValid
		        return local7
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Boolean CanAfford(ProjectM.PrefabGUID styleBlueprintGUID, Unity.Entities.Entity localPlayer)
		System.Int32 local3 = styleBlueprintGUID.GuidHash

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		if (_Initialized == False)
		    System.Int32 10 = 10
		    System.Int32 3 = 3

		    everyoneIsAdmin..ctor(10, 3) //(Int32 capacity, Allocator allocator)
		    System.Int32 10 = 10
		    System.Int32 3 = 3

		    everyoneIsAdmin..ctor(10, 3) //(Int32 capacity, Allocator allocator)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.GetResourceRequirements()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.HasEnoughResources()

		    this.Dispose()
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void ResetSequences(Unity.Entities.Entity operationEntity, ProjectM.UI.BuildMenuWallpaperOperationSequenceData& sequenceData)
		ulong local3 = 0
		sequenceData.TargetEntity = local3
		sequenceData.Orientation = local3
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement> buffer = .GetBuffer<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement item = .Item

		    ProjectM.Shared.DestroyUtility.Destroy()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement> buffer2 = .GetBuffer<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>()
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void DestroyActiveSequences(Unity.Entities.Entity operationEntity)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement> buffer = .GetBuffer<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement item = .Item

		    ProjectM.Shared.DestroyUtility.Destroy()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement> buffer2 = .GetBuffer<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>()
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	static System.Void ResetOperationPreview(Unity.Entities.EntityManager entityManager, ProjectM.UI.BuildMenuWallpaperOperation& operation)
		Unity.Entities.Entity currentPreviewedEntity = operation.CurrentPreviewedEntity

		System.Boolean boolean = .HasComponent<ProjectM.WallpaperStyles>(currentPreviewedEntity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity currentPreviewedEntity2 = operation.CurrentPreviewedEntity

		    System.Boolean boolean2 = .HasComponent<ProjectM.Wallpaper_NotSplit>(currentPreviewedEntity2) //(Entity entity)

		    if (boolean2 != False)
		        Unity.Entities.Entity currentPreviewedEntity3 = operation.CurrentPreviewedEntity

		        ProjectM.Wallpaper_NotSplit componentData = .GetComponentData<ProjectM.Wallpaper_NotSplit>(currentPreviewedEntity3) //(Entity entity)

		        .SetComponentData<ProjectM.Wallpaper_NotSplit>()
		    endif
            
		    Unity.Entities.Entity currentPreviewedEntity4 = operation.CurrentPreviewedEntity

		    System.Boolean boolean3 = .HasComponent<ProjectM.Wallpaper_TwoSplits>(currentPreviewedEntity4) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_180ED52B1
            endif

		    ProjectM.Wallpaper_TwoSplits componentData2 = .GetComponentData<ProjectM.Wallpaper_TwoSplits>(currentPreviewedEntity4) //(Entity entity)

		    .SetComponentData<ProjectM.Wallpaper_TwoSplits>()

		    INSN_180ED52B1:
		    Unity.Entities.Entity currentPreviewedEntity5 = operation.CurrentPreviewedEntity

		    System.Boolean boolean4 = .HasComponent<ProjectM.Wallpaper_FourSplits>(currentPreviewedEntity5) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_180ED5310
            endif

		    ProjectM.Wallpaper_FourSplits componentData3 = .GetComponentData<ProjectM.Wallpaper_FourSplits>(currentPreviewedEntity5) //(Entity entity)

		    .SetComponentData<ProjectM.Wallpaper_FourSplits>()
		endif
        
		ulong local19 = 0

		[instruction error - managed method being called is null]
		operation.CurrentPreviewedEntity = boolean
		operation.OverriddenOrientation = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_180ED5621
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>()

		    if (boolean3 == False)
                goto INSN_180ED5617
            endif
		    return True
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		localUser.Index = boolean

		INSN_180ED5617:
		ulong local18 = 0

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_180ED5621:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		this._InputState = constant1
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		this._InputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		this._InputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		this._InputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		this._InputState.MouseWorldPosition.z = single
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = inputState.
		this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single2
		  = inputState.
		this. = mouseWorldPositionPlayerPlane
		this. = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperation>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperationSequenceData>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant35 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34
		this._OperationQuery = constant36

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant35' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local13[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_13 = constant45
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local16[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_14 = constant54
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperationSequenceData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


