Type: BuildMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	ProjectM.UI.BuildMenuCategoryBlob GetSelectedCategory()

		ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item
		return item



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	ProjectM.UI.BuildMenuTagBlob GetSelectedTag()

		ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item
		System.Int32 _SelectedTagIndex = this._SelectedTagIndex

		ProjectM.UI.BuildMenuTagBlob item2 = item.Item
		return item2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryGetManagedCompositionData(ProjectM.UI.ManagedBuildMenuCompositionData& result)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.UI.ManagedBuildMenuCompositionData>()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryGetManagedTagData(System.Int32 categoryIndex, System.Int32 tagIndex, ProjectM.UI.ManagedBuildMenuTagData& result)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		ProjectM.PrefabGUID _CompositionPrefabGuid = this._CompositionPrefabGuid

		System.Boolean boolean = .TryGet<ProjectM.UI.ManagedBuildMenuCompositionData>()

		if (boolean != False)
		      = local4.
		      = _CompositionPrefabGuid.
		    result. = _CompositionPrefabGuid
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryGetManagedCategoryData(System.Int32 categoryIndex, ProjectM.UI.ManagedBuildMenuCategoryData& result)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.UI.ManagedBuildMenuCompositionData>()

		if (boolean != False)
		      = local3.
		    result. = local3
		    return True
		endif
        
		ulong local11 = 0
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	ProjectM.UI.BuildMenuCompositionBlob GetCompositionBlob()
		ulong local1 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.PrefabGUID _CompositionPrefabGuid = this._CompositionPrefabGuid

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.UI.BuildMenuComposition componentData = .GetComponentData<ProjectM.UI.BuildMenuComposition>(item) //(Entity entity)

		ProjectM.UI.BuildMenuCompositionBlob value = .Value
		return value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean IsHovered()
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu

		UnityEngine.RectTransform rect = _BuildMenu.Rect

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition

		System.Boolean boolean = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant6

		if (local4 == 1)
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(_BuildMenu, local7) //(Object x, Object y)

		    if (boolean != False)
		        ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		        ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu2.BuldingStructureSelectionGroup

		        System.Boolean anyEntrySelected = buldingStructureSelectionGroup.AnyEntrySelected

		        if (anyEntrySelected == False)
		        endif
                
		        ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		        ulong local15 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_BuildMenu3, local15) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_181CBE238
                endif
		        ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		        ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup2 = _BuildMenu4.BuldingStructureSelectionGroup

		        System.Boolean anyEntrySelected2 = buldingStructureSelectionGroup2.AnyEntrySelected

		        if (anyEntrySelected2 == False)
                    goto INSN_181CBE238
                endif

		        INSN_181CBE238:
		        ProjectM.UI.BuildMenu _BuildMenu5 = this._BuildMenu
		        ulong local23 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_BuildMenu5, local23) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_181CBE2DE
                endif
		        ProjectM.UI.BuildMenu _BuildMenu6 = this._BuildMenu
		        ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> buildingCategorySelectionGroup = _BuildMenu6.BuildingCategorySelectionGroup

		        if ( >= 0)
                    goto INSN_181CBE2DA
                endif
		        ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup3 = _BuildMenu6.BuldingStructureSelectionGroup

		        System.Boolean anyEntryHovered = buldingStructureSelectionGroup3.AnyEntryHovered

		        if (anyEntryHovered != False)
                    goto INSN_181CBE2DA
                endif
		        ProjectM.UI.BuildMenu _BuildMenu7 = this._BuildMenu
		        ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> buildingTagSelectionGroup = _BuildMenu7.BuildingTagSelectionGroup

		        INSN_181CBE2DA:

		        INSN_181CBE2DE:
		        ProjectM.UI.BuildMenu _BuildMenu8 = this._BuildMenu
		        ulong local34 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_BuildMenu8, local34) //(Object x, Object y)

		        if (boolean4 == False)
                    goto INSN_181CBE336
                endif
		        ProjectM.UI.BuildMenu _BuildMenu9 = this._BuildMenu

		        if (_BuildMenu9.<Hovered>k__BackingField == False)
                    goto INSN_181CBE336
                endif

		        INSN_181CBE336:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		this._InputStateInitialized = True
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

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ulong local4 = 0
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 capacity, Allocator allocator)
		ulong local5 = 0
		this._UnlockedBlueprints = local4
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 capacity, Allocator allocator)
		this._HoveredBlueprints = local5

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		this._BuildMenuOperation = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity _BuildMenuOperation = this._BuildMenuOperation
		ProjectM.BuildMenuPlacementOperation buildMenuPlacementOperation = new ProjectM.BuildMenuPlacementOperation()

		buildMenuPlacementOperation..ctor()

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager2, _BuildMenuOperation, buildMenuPlacementOperation) //(EntityManager manager, Entity entity, T componentData)
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BuildMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local15[0] = componentType

		[instruction error - managed method being called is null]
		this._BuildMenuQuery = constant44

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalCharacter>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerSettings = constant49

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.ComponentType[] local28 = new Unity.Entities.ComponentType[7]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local28[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local28[1] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local28[2] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'BuildMenuWallpaperOperation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local28[3] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BuildMenuWallpaperOperationSequenceData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local28[4] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'BuildMenuWallpaperOperationActiveSequenceElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local28[5] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local28[6] = componentType8

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local28) //(ComponentType[] types)
		this._WallpaperOperationEntityArchetype = entityArchetype

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local62 = 0
		this._PlacementFeedbackSettingsAccessor = constant71
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 capacity, Allocator allocator)
		this._CategoryPreviouslySelectedTag = local62
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_BuildMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu

		    UnityEngine.GameObject gameObject = _BuildMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnStartRunning()
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_BuildMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu2.BuldingStructureSelectionGroup

		    buldingStructureSelectionGroup.ResetState()
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Terrain.TerrainManager existingSystem3 = world3.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.CollisionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant30
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		ulong local27 = 0
		this._ControllerLocalMousePosition = local27
		this._ControllerLocalMousePosition.z = local27
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world6 = base.World

		_InputSystem.AddInputContext(this, world6, 509) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnStopRunning()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		ulong local3 = 0

		this.RemovePreviewPlacementBuff()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		System.Boolean boolean = .Exists(_WallpaperOperationEntity) //(Entity entity)

		if (boolean == False)
            goto INSN_181CC00F0
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ulong local13 = 0
		Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity

		ProjectM.Shared.DestroyUtility.Destroy(entityManager2, _WallpaperOperationEntity2, local13) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		INSN_181CC00F0:
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowBuildGrid>()
		local19[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		.RemoveComponent<ProjectM.ShowBuildGrid>()

		.Dispose()

		if (entityManager != 0)
            goto INSN_181CC01FD
        endif

		.CancelEditing()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_181CC01FD:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local4 = 0
		ulong local7 = 0

		if (this._InputStateInitialized != local7)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _BuildMenuOperation = this._BuildMenuOperation

		    System.Boolean boolean = this.HasComponent<ProjectM.BuildMenuPlacementOperation>(_BuildMenuOperation) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        Unity.Entities.Entity _BuildMenuOperation2 = this._BuildMenuOperation

		        ProjectM.BuildMenuPlacementOperation componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager2, _BuildMenuOperation2) //(EntityManager manager, Entity entity)

		        componentData.UpdateAtFrameStart()
		    endif
            

		    this.TempUpdatePick()

		    System.Boolean boolean2 = this.TryFindBuildMenu()

		    if (boolean2 == False)
                goto INSN_181CC148D
            endif

		    ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		    System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		    ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item

		    System.Boolean boolean3 = this.ShouldShowCategory(item) //(BuildMenuCategoryBlob& category)

		    if (boolean3 != False)
                goto INSN_181CC0479
            endif

		    if ( <= local1)
                goto INSN_181CC0479
            endif

		    ProjectM.UI.BuildMenuCategoryBlob item2 = compositionBlob.Item

		    System.Boolean boolean4 = this.ShouldShowCategory(item2) //(BuildMenuCategoryBlob& category)

		    if (boolean4 != False)
                goto INSN_181CC046C
            endif
		    local1 += 1

		    INSN_181CC046C:
		    ulong local29 = 0

		    this.SetSelectedCategory(local1) //(Int32 index)

		    INSN_181CC0479:
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu

		    UnityEngine.GameObject gameObject = _BuildMenu.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf == False)
                goto INSN_181CC1443
            endif

		    System.Boolean boolean5 = this.TryGetLocalPlayer(local1, local29) //(Entity& localPlayer, Entity& localUser)

		    if (boolean5 == False)
                goto INSN_181CC1443
            endif

		    ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		    ulong local41 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface = clientSettings.Interface
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    StunShared.UI.Motion2DInOut hoveredMotions = _BuildMenu2.HoveredMotions

		    if (interface.BuildMenuFadeOut != local1)
                goto INSN_181CC0576
            endif

		    INSN_181CC0576:
		    ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu

		    UnityEngine.RectTransform rect = _BuildMenu3.Rect
		    ulong local50 = 0

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    ulong local54 = 0

		    System.Boolean boolean6 = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint(rect, local50, local54) //(RectTransform rect, Vector2 screenPoint, Camera cam)

		    StunShared.UI.Evaluateable/State state = hoveredMotions.Evaluate(boolean6) //(Boolean show)
		    ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu

		    if ( != local1)
                goto INSN_181CC0648
            endif

		    INSN_181CC0648:
		    ProjectM.UI.HUDElementType hideHUDElementsForInventoryBuildings = _BuildMenu4.HideHUDElementsForInventoryBuildings

		    ProjectM.UI.HUDElementController.HideElement(hideHUDElementsForInventoryBuildings) //(HUDElementType elementType)

		    this.UpdateControllerMousePosition(local1) //(Entity localPlayer)
		    ulong local64 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		    ulong local66 = 0

		    System.Int64 workingSet2 = System.Environment.WorkingSet

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean7 = this.Exists(local1) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_181CC081E
            endif
		    ulong local72 = 0

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.Picker componentData2 = this.GetComponentData<ProjectM.Picker>(local72) //(Entity entity)
		      = componentData2.
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    if (componentData2 == 0)
                goto INSN_181CC081E
            endif
		      = componentData2.
		      = componentData2.

		    if (componentData2 <= 2)
                goto INSN_181CC081E
            endif
		    Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		    ulong local78 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (componentData2 == 0)
                goto INSN_181CC081E
            endif
		    workingSet2 = workingSet

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean8 = this.HasComponent<ProjectM.NetworkedSpawnChainChild>()

		    if (boolean8 == False)
                goto INSN_181CC081E
            endif
		    ulong local83 = 0

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    ProjectM.NetworkedSpawnChainChild componentData3 = this.GetComponentData<ProjectM.NetworkedSpawnChainChild>(local83) //(Entity entity)
		      = componentData3.

		    Unity.Entities.Entity syncedEntityOrNull = this.GetSyncedEntityOrNull()

		    INSN_181CC081E:

		    this.TryFindTransformTarget()

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    ProjectM.UI.BuildMenuUtilities.GetObjectEditOptions(entityManager7, local1, syncedEntityOrNull, local4) //(EntityManager entityManager, Entity localPlayer, Entity hoverBlueprintTarget, ObjectEditOptions& editOptions)

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager
		    Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		    System.Boolean boolean9 = this.Exists(_WallpaperOperationEntity) //(Entity entity)

		    if (boolean9 != False)
                goto INSN_181CC0A00
            endif

		    System.Boolean boolean10 = base.HasSingleton<ProjectM.UI.BuildMenuPickedEntity>()

		    if (boolean10 != False)
                goto INSN_181CC09EB
            endif

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    System.Boolean boolean11 = this.HasComponent<ProjectM.EditableTileModel_Client>(syncedEntityOrNull) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_181CC09EB
            endif
		    ulong local100 = 0

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    ProjectM.EditableTileModel_Client componentData4 = this.GetComponentData<ProjectM.EditableTileModel_Client>(local100) //(Entity entity)

		    if (this != 0)
                goto INSN_181CC0988
            endif

		    if (componentData4 != 0)
                goto INSN_181CC0988
            endif

		    INSN_181CC0988:

		    if (this != 0)
                goto INSN_181CC09A2
            endif

		    if (componentData4 != 0)
                goto INSN_181CC09A2
            endif

		    INSN_181CC09A2:

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    this.SetComponentData<ProjectM.EditableTileModel_Client>()

		    INSN_181CC09EB:

		    if ( == local1)
                goto INSN_181CC0A00
            endif

		    this.TrySelectHoverTarget(syncedEntityOrNull) //(Entity hoverTarget)

		    INSN_181CC0A00:
		    ulong local110 = 0

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity _PreviewBuffEntity2 = this._PreviewBuffEntity
		    ulong local113 = 0
		    ulong local114 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 == 0)
                goto INSN_181CC0AAF
            endif
		    ulong local116 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 == 0)
                goto INSN_181CC0B04
            endif

		    System.Boolean isInputPressed = .IsInputPressed()

		    if (isInputPressed != False)
                goto INSN_181CC0AF6
            endif
		    System.Int64 local121 = 1

		    INSN_181CC0AAF:
		    ulong local122 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_181CC0B1C
            endif

		    System.Boolean boolean12 = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>()

		    if (boolean12 != False)
                goto INSN_181CC0B0B
            endif

		    if (local114 != 0)
                goto INSN_181CC0AE9
            endif

		    if (local121 == 0)
                goto INSN_181CC0B27
            endif

		    INSN_181CC0AE9:

		    INSN_181CC0AF6:

		    INSN_181CC0B04:

		    INSN_181CC0B0B:

		    INSN_181CC0B1C:

		    INSN_181CC0B27:
		    ulong local127 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean13 = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>()

		    if (boolean13 == False)
                goto INSN_181CC0BAB
            endif

		    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		    System.Boolean isEditingPickedEntity = ProjectM.UI.BuildMenuUtilities.IsEditingPickedEntity()

		    if (isEditingPickedEntity == False)
                goto INSN_181CC0BAB
            endif

		    INSN_181CC0BAB:
		    ProjectM.UI.BuildMenu _BuildMenu5 = this._BuildMenu
		    ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu5.BuldingStructureSelectionGroup

		    System.Boolean boolean14 = buldingStructureSelectionGroup.TryGetSelectedEntry(local1) //(BuildMenu_StructureEntry& result)

		    if (boolean14 == False)
                goto INSN_181CC0DD3
            endif

		    if ( != local1)
                goto INSN_181CC0DD3
            endif
		      = boolean14.
		    ulong local137 = 0

		    System.Int64 workingSet3 = System.Environment.WorkingSet

		    [instruction error - managed method being called is null]

		    if (workingSet3 == constant99)
                goto INSN_181CC0DD3
            endif
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		      = _PrefabCollectionSystem.

		    Unity.Entities.Entity item3 = local1.Item

		    Unity.Entities.EntityManager entityManager13 = base.EntityManager

		    System.Boolean boolean15 = .HasComponent<ProjectM.WallpaperSet>(item3) //(Entity entity)

		    if (boolean15 != False)
                goto INSN_181CC0CA9
            endif

		    this.EndWallpaperOperation()
		      = boolean15.

		    INSN_181CC0CA9:
		      = boolean15.

		    Unity.Entities.EntityManager entityManager14 = base.EntityManager
		    Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity

		    System.Boolean boolean16 = this.Exists(_WallpaperOperationEntity2) //(Entity entity)
		    ulong local152 = 0

		    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		    if (boolean16 == False)
                goto INSN_181CC0D6A
            endif

		    ProjectM.UI.BuildMenuWallpaperOperation componentData5 = this.GetComponentData<ProjectM.UI.BuildMenuWallpaperOperation>(local152) //(Entity entity)

		    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		    INSN_181CC0D6A:
		    Unity.Entities.EntityArchetype _WallpaperOperationEntityArchetype = this._WallpaperOperationEntityArchetype
		    ulong local160 = 0

		    Unity.Entities.Entity entity = this.CreateEntity(_WallpaperOperationEntityArchetype) //(EntityArchetype archetype)
		    this._WallpaperOperationEntity = entity

		    Unity.Entities.EntityManager entityManager17 = base.EntityManager
		    Unity.Entities.Entity _WallpaperOperationEntity3 = this._WallpaperOperationEntity

		    this.SetComponentData<ProjectM.UI.BuildMenuWallpaperOperation>(_WallpaperOperationEntity3, local160) //(Entity entity, T componentData)
		    ulong local165 = 0

		    INSN_181CC0DD3:
		    ulong local166 = 0

		    [instruction error - managed method being called is null]
		    Unity.Entities.EntityDataAccess* local167 = entityManager17.m_EntityDataAccess

		    if ( == 0)
                goto INSN_181CC0E03
            endif

		    if (local165 != 0)
                goto INSN_181CC0E03
            endif
		    System.Int64 local168 = 1

		    ProjectM.PrefabGUID value = .Value
		    System.Int32 local170 = value.GuidHash

		    INSN_181CC0E03:

		    if (local165 != 0)
                goto INSN_181CC0E1B
            endif

		    this.RemovePreviewPlacementBuff()

		    INSN_181CC0E1B:

		    Unity.Entities.EntityManager entityManager18 = base.EntityManager

		    System.Boolean boolean17 = .Exists(local1) //(Entity entity)

		    if (boolean17 == False)
                goto INSN_181CC0E94
            endif
		    Unity.Entities.Entity _PreviewBuffEntity3 = this._PreviewBuffEntity
		    ulong local177 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean17 == False)
                goto INSN_181CC0E94
            endif

		    Unity.Entities.Entity entity2 = this.CreatePreviewPlacementBuff()
		    this._PreviewBuffEntity = entity2

		    INSN_181CC0E94:
		    ulong local181 = 0

		    Unity.Entities.EntityManager entityManager19 = base.EntityManager
		    Unity.Entities.Entity _PreviewBuffEntity4 = this._PreviewBuffEntity

		    System.Boolean boolean18 = .Exists(_PreviewBuffEntity4) //(Entity entity)

		    if (boolean18 == False)
                goto INSN_181CC1022
            endif

		    Unity.Entities.EntityManager entityManager20 = base.EntityManager

		    ProjectM.PreviewPlacementBuff componentData6 = this.GetComponentData<ProjectM.PreviewPlacementBuff>()

		    Unity.Entities.EntityManager entityManager21 = base.EntityManager

		    .SetComponentData<ProjectM.PreviewPlacementBuff>()

		    Unity.Entities.EntityManager entityManager22 = base.EntityManager
		    Unity.Entities.Entity _PreviewBuffEntity5 = this._PreviewBuffEntity

		    System.Boolean boolean19 = .HasComponent<ProjectM.UI.AnalyzeBloodFountainPlacement>(_PreviewBuffEntity5) //(Entity entity)

		    if (boolean19 == False)
                goto INSN_181CC1022
            endif

		    Unity.Entities.EntityManager entityManager23 = base.EntityManager

		    ProjectM.UI.AnalyzeBloodFountainPlacement componentData7 = this.GetComponentData<ProjectM.UI.AnalyzeBloodFountainPlacement>()

		    INSN_181CC1022:
		    ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		    ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = this.GetChunksAndComplete()
		    ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		    Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		    _CollisionSystem. = constant141
		    Unity.Physics.Broadphase broadphase = collisionWorldAndComplete.Broadphase
		    _CollisionSystem. = broadphase
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant141
		      = collisionWorldAndComplete.
		    _CollisionSystem. = broadphase
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant141
		      = collisionWorldAndComplete.
		    _CollisionSystem. = broadphase
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant141
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant141
		    _CollisionSystem. = constant142
		    Unity.Physics.Broadphase broadphase2 = collisionWorldAndComplete.Broadphase
		    _CollisionSystem.m_StatePtr = broadphase2
		      = collisionWorldAndComplete.
		    _CollisionSystem._StaticBodyWorld = constant142
		      = collisionWorldAndComplete.
		    _CollisionSystem._IsServer = broadphase2
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant142
		      = collisionWorldAndComplete.
		    _CollisionSystem. = broadphase2
		      = collisionWorldAndComplete.
		    _CollisionSystem. = constant142

		    if ( == local181)
                goto INSN_181CC110F
            endif

		    this.UpdatePlacementResult()

		    INSN_181CC110F:

		    this.DoLineOfSightRequirementChecks()

		    Unity.Entities.EntityManager entityManager24 = base.EntityManager
		    Unity.Entities.Entity _BuildMenuOperation3 = this._BuildMenuOperation

		    ProjectM.BuildMenuPlacementOperation componentData8 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager24, _BuildMenuOperation3) //(EntityManager manager, Entity entity)
		    ProjectM.CastleBuilding.Placement.PlacementResult currentPlacementResult = componentData8.CurrentPlacementResult
		    _BuildMenuOperation3.Index = currentPlacementResult
		    _BuildMenuOperation3. = constant142
		    _BuildMenuOperation3. = currentPlacementResult
		    _BuildMenuOperation3. = constant142
		    _BuildMenuOperation3. = currentPlacementResult
		    _BuildMenuOperation3. = constant142
		    _BuildMenuOperation3. = currentPlacementResult
		    _BuildMenuOperation3. = constant142
		    _BuildMenuOperation3. = currentPlacementResult
		    _BuildMenuOperation3. = constant142

		    this.UpdateBlueprintRequirements()
		    ProjectM.UI.BuildMenu _BuildMenu6 = this._BuildMenu
		    ulong local228 = 0

		    Unity.Entities.EntityManager entityManager25 = base.EntityManager
		    SingletonAccessor`1<ProjectM.HUD.BloodFountainPlacementFeedbackSettingsSingleton> _PlacementFeedbackSettingsAccessor = this._PlacementFeedbackSettingsAccessor

		    this.SetData()

		    if ( != 0)
                goto INSN_181CC12E9
            endif

		    this.DoInputs()

		    INSN_181CC12E9:
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    ulong local234 = 0
		    this. = _PlacementFeedbackSettingsAccessor
		    this.m_StatePtr = constant142
		    this._ItemSlotDatas = _PlacementFeedbackSettingsAccessor
		    this._InventoryContextEntriesCache = constant142
		    this._BuildingCategoryData = _PlacementFeedbackSettingsAccessor
		    this._InputSystem = constant142
		    this. = _PlacementFeedbackSettingsAccessor
		    this. = constant142
		    this._BuildMenuQuery.__seqno = _PlacementFeedbackSettingsAccessor
		    this._BuildMenuOperation = constant142

		    this.UpdateInputContext()

		    if ( != local234)
                goto INSN_181CC141F
            endif
		    _GameDataSystem. = _PlacementFeedbackSettingsAccessor
		    _GameDataSystem.m_StatePtr = constant142
		    _GameDataSystem._RegisterManagedDataQuery.__seqno = _PlacementFeedbackSettingsAccessor
		    _GameDataSystem. = constant142
		    _GameDataSystem. = _PlacementFeedbackSettingsAccessor
		    _GameDataSystem. = constant142
		    _GameDataSystem.<ItemHashLookupMap>k__BackingField = _PlacementFeedbackSettingsAccessor
		    _GameDataSystem.<ItemGroupHashLookupMap>k__BackingField = constant142
		    _GameDataSystem.<DropTableDataHashLookupMap>k__BackingField = _PlacementFeedbackSettingsAccessor
		    _GameDataSystem.<BlueprintHashLookupMap>k__BackingField = constant142

		    this.UpdatePreviewPlacementSequences()

		    INSN_181CC141F:

		    this.UpdateTooltip(local1) //(Entity localPlayer)

		    this.UpdateBuildingCategories()

		    this.UpdateBuildingTags()

		    INSN_181CC1443:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean IsWallpaperSelected()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		System.Boolean boolean = .Exists(_WallpaperOperationEntity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateTooltip(Unity.Entities.Entity localPlayer)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		ulong local3 = 0
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu.BuldingStructureSelectionGroup
		ulong local5 = 0

		System.Boolean boolean = buldingStructureSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		          = buldingStructureSelectionGroup.
		    else
		          = buldingStructureSelectionGroup.
		    endif
            
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    ulong local9 = 0

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		    System.Boolean boolean2 = _GameDataSystem.TryGet<ProjectM.UI.ManagedBuildMenuGroupData>(local9, local5) //(PrefabGUID prefabGUID, T& component)

		    if (boolean2 != False)
                goto INSN_181CC8BC9
            endif
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _BuildMenu2.FakeTooltip

		    UnityEngine.RectTransform rect = _GameDataSystem.Rect

		    UnityEngine.Vector3 position = _GameDataSystem.position

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    ulong local21 = 0

		    System.Int32 height = UnityEngine.Screen.height
		      = local24 * height
		     += constant20

		    height..ctor(localPlayer) //(T value)
		    ulong local26 = 0
		    ulong local28 = 0

		    System.Boolean boolean3 = fakeTooltip.SetTooltip()

		    INSN_181CC8BC9:

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
                goto INSN_181CC8BF1
            endif

		    INSN_181CC8BF1:
		     += 32

		    System.String string = .ToString()
		    ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _BuildMenu3.FakeTooltip

		    UnityEngine.RectTransform rect2 = _BuildMenu3.Rect

		    UnityEngine.Vector3 position2 = _BuildMenu3.position

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		    ulong local44 = 0

		    System.Int32 height2 = UnityEngine.Screen.height
		      = local47 * height2
		     += constant31
		      = height2.
		      = height2.
		    ulong local48 = 0

		    System.Boolean boolean4 = fakeTooltip2.SetTooltip()

		    if (boolean4 != False)
                goto INSN_181CC8EA6
            endif
		endif
        
		ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		ProjectM.UI.FakeTooltip fakeTooltip3 = _BuildMenu4.FakeTooltip

		fakeTooltip3.DisableTooltip()

		INSN_181CC8EA6:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void StartOrUpdateWallpaperOperation(ProjectM.PrefabGUID wallpaperBlueprint)
		System.Int32 local2 = wallpaperBlueprint.GuidHash

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		System.Boolean boolean = this.Exists(_WallpaperOperationEntity) //(Entity entity)
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		if (boolean != False)

		    ProjectM.UI.BuildMenuWallpaperOperation componentData = this.GetComponentData<ProjectM.UI.BuildMenuWallpaperOperation>(local8) //(Entity entity)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		else
		    Unity.Entities.EntityArchetype _WallpaperOperationEntityArchetype = this._WallpaperOperationEntityArchetype
		    ulong local16 = 0

		    Unity.Entities.Entity entity = this.CreateEntity(_WallpaperOperationEntityArchetype) //(EntityArchetype archetype)
		    this._WallpaperOperationEntity = entity

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		endif
        
		Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity

		this.SetComponentData<ProjectM.UI.BuildMenuWallpaperOperation>(_WallpaperOperationEntity2, local16) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void EndWallpaperOperation()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		System.Boolean boolean = .Exists(_WallpaperOperationEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity
		    ulong local11 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager2, _WallpaperOperationEntity2, local11) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void TempUpdatePick()
		. = 18446744073709551614
		ulong local1 = 0
		System.Single single = this._InputState.MouseWorldPosition.z

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TempUpdatePick_LambdaJob0_entityQuery = this.<>TempUpdatePick_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TempUpdatePick_LambdaJob0_profilerMarker = this.<>TempUpdatePick_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0>(local7, <>TempUpdatePick_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateAtStartOfFrame()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _BuildMenuOperation = this._BuildMenuOperation

		System.Boolean boolean = .HasComponent<ProjectM.BuildMenuPlacementOperation>(_BuildMenuOperation) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _BuildMenuOperation2 = this._BuildMenuOperation

		    ProjectM.BuildMenuPlacementOperation componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager2, _BuildMenuOperation2) //(EntityManager manager, Entity entity)

		    componentData.UpdateAtFrameStart()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void SetSelectedCategory(System.Int32 index)
		System.Int32 _SelectedTagIndex = this._SelectedTagIndex
		System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		.set_Item(_SelectedCategoryIndex, _SelectedTagIndex) //(TKey key, TValue value)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		this._SelectedCategoryIndex = index
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu.BuldingStructureSelectionGroup

		buldingStructureSelectionGroup.ResetState()

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)

		    ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		    System.Int32 _SelectedCategoryIndex2 = this._SelectedCategoryIndex

		    ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item
		    ulong local12 = 0

		    if ( > local12)

		        ProjectM.UI.BuildMenuTagBlob item2 = item.Item

		        System.Boolean boolean2 = this.ShouldShowTag(item2) //(BuildMenuTagBlob& tag)

		        if (boolean2 == False)
		            local12 += 1
		        else
		            this._SelectedTagIndex = local12
		        endif
                

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		        System.Boolean boolean3 = .Exists(_WallpaperOperationEntity) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181CC1791
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity
		        ulong local26 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager2, _WallpaperOperationEntity2, local26) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		        INSN_181CC1791:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void SetSelectedTag(System.Int32 index)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		this._SelectedTagIndex = index
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu.BuldingStructureSelectionGroup

		buldingStructureSelectionGroup.ResetState()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _WallpaperOperationEntity = this._WallpaperOperationEntity

		System.Boolean boolean = .Exists(_WallpaperOperationEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity _WallpaperOperationEntity2 = this._WallpaperOperationEntity
		    ulong local15 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager2, _WallpaperOperationEntity2, local15) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryFindBuildMenu()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0 enumeratorInstance = new ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local15 = 0

		    .ScheduleTimeInitialize(this, enumeratorInstance) //(BuildMenuMapper componentSystem, <>c__DisplayClass54_0 displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>TryFindBuildMenu_LambdaJob0_entityQuery = this.<>TryFindBuildMenu_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>TryFindBuildMenu_LambdaJob0_profilerMarker = this.<>TryFindBuildMenu_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0>(local15, <>TryFindBuildMenu_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    ulong local22 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local15) //(IntPtr markerPtr)

		    if (constant34 != 0)
                goto INSN_181CC25DE
            endif

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    .SetSelectedCategory(local26) //(Int32 index)
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor(enumeratorInstance, {'<TryFindBuildMenu>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    action. = action
		    //UNKNOWN CLASS OFFSET READ HERE

		    action.ResetState()
		    ulong local29 = 0

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean2 = .Exists(local29) //(Entity entity)

		    if (boolean2 != False)
		        ulong local33 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager
		        ulong local36 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager2, local33, local36) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		    action2..ctor(enumeratorInstance, {'<TryFindBuildMenu>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    action2. = action2
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Action action3 = new System.Action()

		    action3..ctor()

		    System.Delegate delegate = System.Delegate.Combine(action2, action3) //(Delegate a, Delegate b)

		    if (delegate == 0)
                goto INSN_181CC2422
            endif

		    if (delegate == 0)
                goto INSN_181CC2635
            endif

		    INSN_181CC2422:
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Action action4 = new System.Action()

		    action4..ctor()

		    System.Delegate delegate2 = System.Delegate.Combine(action2, action4) //(Delegate a, Delegate b)

		    if (delegate2 == 0)
                goto INSN_181CC2493
            endif

		    if (delegate2 == 0)
                goto INSN_181CC2623
            endif

		    INSN_181CC2493:

		    .SetInventoryItemBuildMode(True) //(Boolean newValue)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local48 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    StunShared.UI.UIHelper.SetActive(local22, local48) //(GameObject gameObject, Boolean isActive)
		    local22 += 1
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean3 = UnityEngine.Object.op_Equality()
		System.Boolean local53 = boolean3 == False
		return local53
		throw new System.NullReferenceException()

		INSN_181CC25DE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnBuildMenuEnabled()

		if ( != 0)
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu

		    _BuildMenu.SetInventoryItemBuildMode(True) //(Boolean newValue)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    ulong local4 = 0
		    UnityEngine.GameObject[] itemBuildModeHiddenUI = _BuildMenu2.ItemBuildModeHiddenUI

		    if (local4 < itemBuildModeHiddenUI.Length)
		        UnityEngine.GameObject[] itemBuildModeHiddenUI2 = _BuildMenu2.ItemBuildModeHiddenUI
		        ulong local8 = 0
		        UnityEngine.GameObject gameObject = itemBuildModeHiddenUI2[local4]

		        StunShared.UI.UIHelper.SetActive(gameObject, local8) //(GameObject gameObject, Boolean isActive)
		        ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		        local4 += 1
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnBuildMenuDisabled()
		ulong local1 = 0
		ulong local2 = 0
		this._BuildingFromInventoryItem = local1
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		UnityEngine.GameObject[] itemBuildModeHiddenUI = _BuildMenu.ItemBuildModeHiddenUI

		if (local2 < itemBuildModeHiddenUI.Length)
		    UnityEngine.GameObject[] itemBuildModeHiddenUI2 = _BuildMenu.ItemBuildModeHiddenUI
		    UnityEngine.GameObject gameObject = itemBuildModeHiddenUI2[local2]

		    StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    local2 += 1
		endif
        
		ulong local10 = 0

		_BuildMenu.SetInventoryItemBuildMode(local10) //(Boolean newValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void DisableBuildingFromInventoryItem()
		ulong local1 = 0
		ulong local2 = 0
		this._BuildingFromInventoryItem = local1
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		UnityEngine.GameObject[] itemBuildModeHiddenUI = _BuildMenu.ItemBuildModeHiddenUI

		if (local2 < itemBuildModeHiddenUI.Length)
		    UnityEngine.GameObject[] itemBuildModeHiddenUI2 = _BuildMenu.ItemBuildModeHiddenUI
		    UnityEngine.GameObject gameObject = itemBuildModeHiddenUI2[local2]

		    StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    local2 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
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
                goto INSN_181CC2D91
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>()

		    if (boolean3 == False)
                goto INSN_181CC2D87
            endif
		    return True
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		localUser.Index = boolean

		INSN_181CC2D87:
		ulong local18 = 0

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_181CC2D91:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateControllerMousePosition(Unity.Entities.Entity localPlayer)
		System.Int32 4 = 4

		System.Single analogValue = .GetAnalogValue(4) //(AnalogInput inputType)
		System.Int32 8 = 8

		System.Single analogValue2 = .GetAnalogValue(8) //(AnalogInput inputType)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<Unity.Transforms.Translation>(localPlayer) //(Entity entity)

		if (boolean != False)
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>(local11) //(Entity entity)
		      = componentData.
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.CameraUser>(localPlayer) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181CC5B40
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.CameraUser componentData2 = this.GetComponentData<ProjectM.CameraUser>(localPlayer) //(Entity entity)
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.HybridCamera sharedComponentData = this.GetSharedComponentData<ProjectM.HybridCamera>(local20) //(Entity entity)

		UnityEngine.Transform transform = .transform

		UnityEngine.Vector3 forward = .forward
		System.Single single = forward.z

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z

		[instruction error - managed method being called is null]
		  = single2.

		INSN_181CC5B40:
		System.Single single3 = this._ControllerLocalMousePosition.z
		ulong local42 = 0

		System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		this._ControllerLocalMousePosition.z = single3
		this._ControllerWorldMousePosition.z = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void TryFindTransformTarget(Unity.Entities.Entity localPlayer, Unity.Entities.Entity& transformTarget)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		transformTarget.Index = local3

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.BuildMenuPickedEntity>()

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity

		    System.Boolean boolean2 = this.HasComponent<ProjectM.PreviewPlacementBuff>(_PreviewBuffEntity) //(Entity entity)

		    if (boolean2 != False)
		        ulong local11 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.PreviewPlacementBuff componentData = .GetComponentData<ProjectM.PreviewPlacementBuff>(local11) //(Entity entity)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		        Unity.Entities.Entity item = .Item

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean3 = this.HasComponent<ProjectM.UpgradeableFromTileModel>(item) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean4 = this.Exists(localPlayer) //(Entity entity)

		            if (boolean4 != False)
		                ulong local31 = 0

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                ProjectM.Picker componentData2 = this.GetComponentData<ProjectM.Picker>(local31) //(Entity entity)
		                  = componentData2.

		                if (this != 0)
		                      = componentData2.

		                    if (componentData2 != 2)

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        System.Boolean boolean5 = this.HasComponent<ProjectM.PrefabGUID>()

		                        if (boolean5 != False)

		                            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                            ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		                            System.Int32 local44 = componentData3.GuidHash

		                            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                            ProjectM.UpgradeableFromTileModel componentData4 = this.GetComponentData<ProjectM.UpgradeableFromTileModel>(item) //(Entity entity)

		                            ProjectM.UpgradeableFromTileModelData value = .Value

		                            if ( > local4)

		                                ProjectM.UpgradeableFromTileModelData value2 = .Value

		                                ProjectM.PrefabGUID item2 = .Item

		                                [instruction error - managed method being called is null]

		                                if (item2 != 0)
                                            goto INSN_181CC29FE
                                        endif
		                                local4 += 1

		                                ProjectM.UpgradeableFromTileModelData value3 = .Value
		                            endif
                                    
		                        endif
                                
		                    endif
                            
		                    return

		                    INSN_181CC29FE:
		                    transformTarget.Index = localPlayer
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void TryGetHoverTarget(Unity.Entities.Entity localPlayer, Unity.Entities.Entity& hoverBlueprintTarget, Unity.Entities.Entity& hoverEffectTarget)
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local6 = 0
		hoverBlueprintTarget.Index = local4

		[instruction error - managed method being called is null]
		hoverEffectTarget.Index = local4

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(localPlayer) //(Entity entity)

		if (boolean != False)
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Picker componentData = this.GetComponentData<ProjectM.Picker>(local11) //(Entity entity)
		      = componentData.

		    if (componentData != 0)
		          = componentData.

		        if (componentData > 2)
		            Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		            ulong local15 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (componentData != 0)
		                hoverBlueprintTarget.Index = componentData
		                hoverEffectTarget.Index = componentData

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean2 = this.HasComponent<ProjectM.NetworkedSpawnChainChild>()

		                if (boolean2 != False)
		                    ulong local20 = 0

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    ProjectM.NetworkedSpawnChainChild componentData2 = this.GetComponentData<ProjectM.NetworkedSpawnChainChild>(local20) //(Entity entity)
		                      = componentData2.

		                    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		                    hoverBlueprintTarget.Index = syncedEntityOrNull
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateEditableModelEffect(Unity.Entities.Entity hoverBlueprintTarget, Unity.Entities.Entity hoverEffectTarget, ProjectM.UI.BuildMenuUtilities/ObjectEditOptions editOptions)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.EditableTileModel_Client>(hoverBlueprintTarget) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.EditableTileModel_Client componentData = this.GetComponentData<ProjectM.EditableTileModel_Client>()

		    if (constant13 == 0)
		    else

		        if (constant13 == 0)
		        else
		            System.Boolean canRepair = editOptions.CanRepair
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        .SetComponentData<ProjectM.EditableTileModel_Client>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void TrySelectHoverTarget(Unity.Entities.Entity hoverTarget)
		ulong local2 = 0
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_BuildMenu, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu

		    if (_BuildMenu2.<Hovered>k__BackingField == False)

		        System.Boolean isInputDown = .IsInputDown(0x4000000000) //(InputFlag flag)

		        if (isInputDown != False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = .Exists(hoverTarget) //(Entity entity)

		            if (boolean2 == False)
                        goto INSN_181CC33D0
                    endif

		            System.Boolean boolean3 = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>(local2) //(Entity& value)

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean4 = .RemoveComponent<ProjectM.UI.BuildMenuPickedEntity>(local2) //(Entity entity)
		            endif
                    

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean5 = .AddComponent<ProjectM.UI.BuildMenuPickedEntity>(hoverTarget) //(Entity entity)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean6 = .AddComponent<ProjectM.IsEditingTileModel>(hoverTarget) //(Entity entity)

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(hoverTarget) //(Entity entity)

		            Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.StartEditTileModelEvent>()
		        endif
                
		        return

		        INSN_181CC33D0:

		        UnityEngine.Debug.LogError("BuildMenu - Tried to set HoverTarget to an entity that does not exists.") //(Object message)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryGetEditingEntity(Unity.Entities.Entity localPlayer, Unity.Entities.Entity& entity)
		ulong local3 = 0

		[instruction error - managed method being called is null]
		entity.Index = 

		System.Boolean boolean = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean isEditingPickedEntity = ProjectM.UI.BuildMenuUtilities.IsEditingPickedEntity()

		    if (isEditingPickedEntity != False)
		        entity.Index = local4
		        return True
		    endif
            
		    ulong local10 = 0
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	Unity.Entities.Entity CreatePreviewPlacementBuff(Unity.Entities.Entity localPlayer, System.Boolean hasEditingEntity, System.Boolean isNewBuildingSelected, Unity.Entities.Entity editingEntity, Unity.Entities.Entity transformTarget, ProjectM.PrefabGUID newBuildingPrefabGUID)
		System.Int32 112 = 112

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		ulong local12 = 0

		[instruction error - managed method being called is null]

		if (hasEditingEntity != False)
		    ulong local14 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Transforms.Rotation componentData = this.GetComponentData<Unity.Transforms.Rotation>(local14) //(Entity entity)

		    System.Single angleFromQuaternion = ProjectM.Tiles.TileUtility.GetAngleFromQuaternion()
		    ulong local19 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(local19) //(Entity entity)
		endif
        
		ulong local22 = 0
		hasEditingEntity += 1
		ulong local24 = 0
		System.Single single = this._InputState.MouseWorldPosition.z
		System.Single single2 = this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.z
		ulong local27 = 0

		System.Boolean isInputPressed = .IsInputPressed(0x80000000000000) //(InputFlag flag)
		System.Boolean local29 = isInputPressed == False
		ulong local30 = 0

		System.Boolean isInputPressed2 = .IsInputPressed(0x100000000000000) //(InputFlag flag)
		System.Boolean local32 = isInputPressed2 == False

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean = this.AddComponentData<ProjectM.PreviewPlacementBuff>(entity, local30) //(Entity entity, T componentData)
		ProjectM.BuildMenuPlacementOperation buildMenuPlacementOperation = new ProjectM.BuildMenuPlacementOperation()

		buildMenuPlacementOperation..ctor()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager5, entity, buildMenuPlacementOperation) //(EntityManager manager, Entity entity, T componentData)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void RemovePreviewPlacementBuff()
		ulong local1 = 0
		System.Int32 112 = 112
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		ulong local3 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(_PreviewBuffEntity, local1) //(Entity lhs, Entity rhs)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.PreviewPlacementBuff componentData = .GetComponentData<ProjectM.PreviewPlacementBuff>()
		    Unity.Entities.Entity editingEntity = componentData.EditingEntity
		    ProjectM.PrefabGUID blueprintPrefabGuid = componentData.BlueprintPrefabGuid
		    Unity.Mathematics.float3 mouseWorldPosition = componentData.MouseWorldPosition
		    System.Single single = componentData.MouseWorldPositionPlayerPlaneTerrainProjection.y
		    System.Boolean has_value = componentData.LastSnappedPosition.has_value
		    System.Boolean has_value2 = componentData.LastRotation.has_value

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.PreviewPlacementBuffSystem.DestroyPreviewBuffPreview()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity _PreviewBuffEntity2 = this._PreviewBuffEntity

		    .DestroyEntity(_PreviewBuffEntity2) //(Entity entity)
		    ulong local25 = 0

		    [instruction error - managed method being called is null]
		    this._PreviewBuffEntity = entityManager3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void DoLineOfSightRequirementChecks(Unity.Entities.Entity localPlayer, ProjectM.Terrain.TerrainChunkLookup terrainChunks, System.Boolean& lineOfSightRequirementPassed)
		ulong local4 = 0
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 == 0)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.PreviewPlacementBuff componentData = this.GetComponentData<ProjectM.PreviewPlacementBuff>(local8) //(Entity entity)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = this.HasComponent<ProjectM.BlueprintData>(local16) //(Entity entity)

		        if (boolean2 != False)
		            ulong local19 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.BlueprintData componentData2 = this.GetComponentData<ProjectM.BlueprintData>(local19) //(Entity entity)

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<Unity.Transforms.Translation>(localPlayer) //(Entity entity)

		            if (boolean3 != False)
		                ulong local28 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 == False)
		                    ulong local30 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local30) //(Entity entity)
		                    ulong local33 = 0
		                      = componentData3.

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>(local33) //(Entity entity)
		                      = componentData4.

		                    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		                      = bufferFromEntity.

		                    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		                      = bufferFromEntity2.

		                    System.Boolean boolean4 = ProjectM.LineOfSightUtility.LineOfSight()
		                    lineOfSightRequirementPassed.m_value = boolean4
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdatePlacementResult(Unity.Entities.Entity localPlayer, Unity.Entities.Entity previewBuffEntity, ProjectM.UI.BuildMenuMapper/IdentifiedPlacementOperation placementOperation)
		ulong local6 = 0
		ulong local7 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _BuildMenuOperation = this._BuildMenuOperation

		ProjectM.BuildMenuPlacementOperation componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.BuildMenuPlacementOperation>(entityManager, _BuildMenuOperation) //(EntityManager manager, Entity entity)
		componentData.KeepPlacementResultForNextFrame = local7
		ulong local20 = 0

		if (constant20 != 3)

		    [instruction error - managed method being called is null]
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.PreviewPlacementBuff>(previewBuffEntity) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.PreviewPlacementBuff componentData2 = .GetComponentData<ProjectM.PreviewPlacementBuff>()
		        Unity.Entities.Entity editingEntity = componentData2.EditingEntity
		        ProjectM.PrefabGUID blueprintPrefabGuid = componentData2.BlueprintPrefabGuid
		        Unity.Mathematics.float3 mouseWorldPosition = componentData2.MouseWorldPosition
		        System.Single single = componentData2.MouseWorldPositionPlayerPlaneTerrainProjection.y
		        System.Boolean has_value = componentData2.LastSnappedPosition.has_value
		        System.Boolean has_value2 = componentData2.LastRotation.has_value
		        Unity.Entities.Entity editingEntity2 = componentData2.EditingEntity
		        ProjectM.PrefabGUID blueprintPrefabGuid2 = componentData2.BlueprintPrefabGuid
		        Unity.Mathematics.float3 mouseWorldPosition2 = componentData2.MouseWorldPosition
		        System.Single single2 = componentData2.MouseWorldPositionPlayerPlaneTerrainProjection.y
		        System.Boolean has_value3 = componentData2.LastSnappedPosition.has_value
		        System.Boolean has_value4 = componentData2.LastRotation.has_value

		        Unity.Entities.Entity item = .Item
		    endif
            

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 == False)
                goto INSN_181CC731B
            endif

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean3 = .Exists()

		    if (boolean3 == False)
                goto INSN_181CC731B
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData3.

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    Unity.Transforms.Rotation componentData4 = .GetComponentData<Unity.Transforms.Rotation>()

		    INSN_181CC731B:
		    ulong local58 = 0
		    ulong local61 = 0

		    componentData.SetNewPlacementResult()
		    return
		endif
        
		ulong local63 = 0
		ulong local64 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		if (_Initialized == False)
            goto INSN_181CC74FF
        endif

		INSN_181CC74FF:

		System.Boolean boolean4 = .HasLocalBuildingDebuggingSingleton()

		System.Boolean isInputDown = .IsInputDown()

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()

		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		System.Int32 version = operation.TileModelPrefab.Version
		Unity.Transforms.Rotation newRotation = operation.NewRotation
		System.Boolean skipNetworkedChildren = operation.SkipNetworkedChildren
		ulong local94 = 0

		if (constant66 != 3)
            goto INSN_181CC76C9
        endif

		if (operation == 0)
            goto INSN_181CC76C9
        endif

		if (componentData.CurrentPlacementResult == local94)
            goto INSN_181CC76C9
        endif
		System.Int32 version2 = operation.TileModelPrefab.Version
		Unity.Transforms.Rotation newRotation2 = operation.NewRotation
		System.Boolean skipNetworkedChildren2 = operation.SkipNetworkedChildren

		System.Boolean boolean5 = .Equals()
		System.Int64 local102 = 1

		INSN_181CC76C9:

		if (local102 != 0)
            goto INSN_181CC78AF
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		if (local7 != 0)
            goto INSN_181CC77E1
        endif

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		ulong local111 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_181CC7750
        endif
		 += 8

		INSN_181CC7750:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DoPlacementRequest_profilerMarker = this.<>DoPlacementRequest_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local7 != 0)
            goto INSN_181CC7A4F
        endif

		[instruction error - managed method being called is null]

		INSN_181CC77E1:

		[instruction error - managed method being called is null]

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequestWithDebug.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequestWithDebug>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local7 != 0)
            goto INSN_181CC7A5A
        endif

		[instruction error - managed method being called is null]

		INSN_181CC78AF:
		  = componentData.
		ulong local137 = 0

		if (<>c__DisplayClass_DoPlacementRequestWithDebug == 0)
            goto INSN_181CC7968
        endif

		System.Int32 length = .Length
		System.Boolean local140 = length > 0

		INSN_181CC7968:
		throw new System.NullReferenceException()

		INSN_181CC7A4F:

		INSN_181CC7A5A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean TryIdentifyPlacementOperation(Unity.Entities.Entity transformTarget, Unity.Entities.Entity hoveredEntity, ProjectM.UI.BuildMenuUtilities/ObjectEditOptions hoveredEditOptions, ProjectM.UI.BuildMenuMapper/IdentifiedPlacementOperation& result)
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local7 = 0
		. = 0
		ulong local8 = 0
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local5 != 0)
		    ulong local11 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local5 != 0)

		        System.Boolean isInputPressed = .IsInputPressed(0x100000000000) //(InputFlag flag)

		        if (isInputPressed != False)
                    goto INSN_181CC3126
                endif
		        . = 1
		    endif
            

		    INSN_181CC3126:

		    if ( != 0)
		    endwhile
            
		    goto INSN_181CC313C
            
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local5 != 0)
            goto INSN_181CC3197
        endif

		System.Boolean boolean = base.TryGetSingletonEntity<ProjectM.UI.BuildMenuPickedEntity>(local5) //(Entity& value)

		if (boolean != False)
            goto INSN_181CC3185
        endif

		if (local8 != 0)
            goto INSN_181CC3178
        endif

		INSN_181CC3178:

		INSN_181CC3185:

		INSN_181CC3197:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void AddStructureToUi(ProjectM.UI.BuildMenuStructureBlob& structure, System.Int32 index, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		ulong local4 = 0
		ulong local5 = 0

		if ( != local4)
		    ulong local6 = 0

		    ProjectM.PrefabGUID item = .Item
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		    System.Boolean boolean = .TryGet<ProjectM.ManagedBlueprintData>()

		    if (boolean != False)
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data> list = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_SubStructureEntry_Data>()

		        list..ctor()
		        ulong local13 = 0

		        if ( > local5)

		            ProjectM.PrefabGUID item2 = list.Item

		            System.Boolean boolean2 = .Contains()

		            if (boolean2 != False)

		                System.Boolean boolean3 = .Contains()

		                if (boolean3 == False)

		                    System.Boolean boolean4 = .Add()
		                endif
                        
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		                Unity.Entities.Entity item3 = .Item
		                ulong local21 = 0

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = this.GetBuffer<ProjectM.BlueprintRequirementBuffer>(local21) //(Entity entity)
		                ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		                ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem2.ManagedDataRegistry

		                System.Boolean boolean5 = .TryGet<ProjectM.ManagedBlueprintData>()

		                if (boolean5 == False)
                            goto INSN_181CBB825
                        endif

		                Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		                System.Int32 canCraftAmount = ProjectM.BlueprintUtilities.GetCanCraftAmount()

		                if (local13 == 0)
                            goto INSN_181CBB792
                        endif

		                INSN_181CBB792:
		                System.Boolean local33 = canCraftAmount > 0
		                  = local5.
		                  = local5.
		                System.Boolean local34 = canCraftAmount == 0
		                  = local5.

		                list.Add(local5) //(T item)

		                INSN_181CBB825:
		            endif
                    
		            local5 += 1

		            if (local5 == 0)
                        goto INSN_181CBBB96
                    endif

		            if (local5 == 1)
                        goto INSN_181CBBA4B
                    endif
		            ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		            ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem3.ManagedDataRegistry

		            System.Boolean boolean6 = .TryGet<ProjectM.UI.ManagedBuildMenuGroupData>()

		            if (boolean6 == False)
                        goto INSN_181CBBB96
                    endif
		            local5 += 16

		            System.Boolean isEmpty = local5.IsEmpty

		            if (isEmpty != False)
                        goto INSN_181CBB90D
                    endif
		            local5 += 32

		            System.Boolean isEmpty2 = local5.IsEmpty

		            if (isEmpty2 != False)
                        goto INSN_181CBB90D
                    endif
		              = local5.

		            System.Boolean boolean7 = UnityEngine.Object.op_Equality()

		            INSN_181CBB90D:
		            System.Int64 local46 = 1

		            if ( > 0)
                        goto INSN_181CBB925
                    endif
		            ulong local47 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_181CBB925:
		            T[] _items = list._items
		            T local49 = _items[0]
		            T local50 = _items[2]

		            if (local46 == 0)
                        goto INSN_181CBB952
                    endif

		            INSN_181CBB952:
		            ulong local52 = 0

		            [instruction error - managed method being called is null]

		            if (local46 == 0)
                        goto INSN_181CBB967
                    endif

		            INSN_181CBB967:
		              = local5.
		            ulong local54 = 0
		            System.Boolean local55 = local13 == 0

		            System.Boolean boolean8 = .Contains()
		            System.Boolean local57 = boolean8 == False

		            if (local46 == 0)
                        goto INSN_181CBB9D9
                    endif

		            INSN_181CBB9D9:
		              = local5.
		              = local5.
		            System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas = this._ItemSlotDatas

		            INSN_181CBBA4B:

		            if ( > 0)
                        goto INSN_181CBBA61
                    endif
		            ulong local59 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_181CBBA61:
		            T[] _items2 = list._items
		            ulong local61 = 0
		            T local62 = _items2[0]
		            T local63 = _items2[2]
		            T local64 = _items2[2]
		            T local65 = _items2[0]

		            [instruction error - managed method being called is null]
		            System.Boolean local66 = _items2 == 0

		            System.Boolean boolean9 = .Contains(list) //(T item)
		            System.Boolean local68 = boolean9 == False
		            ulong local70 = 0
		              = local5.
		              = local5.
		            System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas2 = this._ItemSlotDatas

		            _ItemSlotDatas2.Add(local70) //(T item)
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateBlueprintRequirements(Unity.Entities.Entity localPlayer, Unity.Entities.Entity localUserEntity, ProjectM.CastleBuilding.Placement.PlacementResult placementResult, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.ServerGameBalanceSettings& serverSettings, System.Boolean& allRequirementsMet)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0
		System.Collections.Generic.List`1<System.Int32> _AddedItemHashes = this._AddedItemHashes

		_AddedItemHashes.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas = this._ItemSlotDatas

		_ItemSlotDatas.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.BlueprintRequirementEntry/Data> _Requirements = this._Requirements

		_Requirements.Clear()

		this.UpdateUnlockedBlueprints(localUserEntity) //(Entity localUserEntity)

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked2 = syncedServerDebugSettings2.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin2 = syncedServerDebugSettings2.EveryoneIsAdmin
		System.Boolean _Initialized2 = syncedServerDebugSettings2._Initialized

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()

		ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager2, localPlayer, local7) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    ProjectM.UI.BuildMenuTagBlob selectedTag = this.GetSelectedTag()

		    if ( > local8)

		        ProjectM.UI.BuildMenuStructureBlob item = selectedTag.Item

		        this.AddStructureToUi(item, local8, local7) //(BuildMenuStructureBlob& structure, Int32 index, NativeArray`1 inventory)
		        local8 += 1
		    endif
            

		    if ( == 0)
                goto INSN_181CC45FB
            endif
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas2 = this._ItemSlotDatas

		    while (local8 < )
		        ulong local37 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _ItemSlotDatas2._items
		        T t = _items[local8]

		        if ( != 0)

		            while (local8 < )
		                ulong local40 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T t2 = _items[local8]

		                local40.set_Item(local8, t2) //(Int32 index, T value)
		                local8 += 1
		                local8 += 40
		            endwhile
                    
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas3 = this._ItemSlotDatas

		        _ItemSlotDatas3.set_Item()
		        local8 += 1
		        local8 += 72
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas4 = this._ItemSlotDatas
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas5 = this._ItemSlotDatas

		    while (local8 < )
		        ulong local46 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = _ItemSlotDatas5._items
		        T t3 = _items2[local8]

		        System.Boolean boolean2 = .Contains()

		        if (boolean2 != False)
		            System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas6 = this._ItemSlotDatas

		            _ItemSlotDatas6.set_Item()
		        endif
                
		        local8 += 1
		        local8 += 72
		        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas7 = this._ItemSlotDatas
		    endwhile
            

		    if ( != local8)
                goto INSN_181CC4E97
            endif
		    System.Int32 96 = 96
		    ulong local54 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		      = ray.
		    System.Single single = ray.Ray.m_Displacement.z
		    Unity.Physics.QueryContext queryContext = ray.QueryContext
		    System.UInt32 numColliderKeyBits = ray.QueryContext.NumColliderKeyBits
		      = ray.
		      = ray.
		     += 48

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_181CC4A18
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = .HasComponent<ProjectM.Pylonstation>()

		    if (boolean3 == False)
                goto INSN_181CC4A18
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    INSN_181CC4A18:

		    System.Boolean boolean4 = ProjectM.Physics.Raycasting.Single()

		    if (boolean4 == False)
                goto INSN_181CC4BBC
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local7) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_181CC4BBC
            endif

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    ProjectM.CastleBuilding.CastleHeartConnection componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		      = componentData3.

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local86 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)
                goto INSN_181CC4BBC
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    ProjectM.Pylonstation componentData4 = .GetComponentData<ProjectM.Pylonstation>()
		    System.Int32 pylonCount = componentData4.PylonCount
		    System.Int32 slotsPerLevel = componentData4.SlotsPerLevel
		    System.Int32 minutesRemaining = componentData4.MinutesRemaining
		    ProjectM.SequenceGUID levelUpGuid = componentData4.LevelUpGuid
		      = componentData4.
		    System.Int64 local96 = 1

		    INSN_181CC4BBC:

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.Network.UserHeartCount>(localUserEntity) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_181CC4C12
            endif

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    ProjectM.Network.UserHeartCount componentData5 = .GetComponentData<ProjectM.Network.UserHeartCount>(localUserEntity) //(Entity entity)

		    INSN_181CC4C12:
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas8 = this._ItemSlotDatas

		    while (local8 < )
		        ulong local105 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = _ItemSlotDatas8._items
		        T t4 = _items3[local8]

		        if (local8 != 16)

		            if (local8 != 3)

		                if (local8 != 17)
		                else

		                    if (local96 != 0)

		                        T item4 = .Item
		                          = .
		                    else

		                        if (local96 != 0)

		                            T item5 = .Item
		                        else

		                            if ( != local8)
		                                ulong local112 = 0

		                                ProjectM.UserCastleLimit/StructData item6 = _items3.Item
		                            endif
                                    
		                        endif
                                

		                        if (constant155 != 3)

		                            if (constant155 != 2)

		                                if (constant155 == 1)

		                                    if (local96 != 0)
		                                    else

		                                        if (local96 != 0)
		                                        else

		                                            if (local96 != 0)
		                                            endif
                                                    
		                                        endif
                                                
		                                        System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas9 = this._ItemSlotDatas

		                                        _ItemSlotDatas9.set_Item()
		                                    endif
                                            
		                                    local8 += 1
		                                    local8 += 72
		                                    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas10 = this._ItemSlotDatas
		                                endwhile
                                        
		                                goto INSN_181CC4F75
                                        

		                                while (local8 < )
		                                    ulong local120 = 0

		                                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                                    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas11 = this._ItemSlotDatas
		                                    T[] _items4 = _ItemSlotDatas10._items
		                                    T t5 = _items4[local8]

		                                    _ItemSlotDatas11.set_Item()
		                                    local8 += 1
		                                    local8 += 72
		                                    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> _ItemSlotDatas12 = this._ItemSlotDatas
		                                endwhile
                                        

		                                this.AddResourceCosts()

		                                System.Int32 int32 = .Count()

		                                if (int32 != 0)
                                            goto INSN_181CC510D
                                        endif

		                                System.Int32 int322 = .Count()

		                                if (int322 == 0)
                                            goto INSN_181CC510D
                                        endif

		                                Unity.Collections.NativeHashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		                                System.Boolean boolean7 = .MoveNext()

		                                if (boolean7 == False)
                                            goto INSN_181CC50D0
                                        endif

		                                ProjectM.PrefabGUID current = .Current
		                                System.Int32 local132 = current.GuidHash

		                                System.Boolean boolean8 = .Add(local132) //(T item)

		                                INSN_181CC50D0:

		                                .Dispose()

		                                if (local134 != 0)
                                            goto INSN_181CC530C
                                        endif

		                                INSN_181CC510D:
		                                System.Comparison`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> <>9__72_0 = ProjectM.UI.BuildMenuMapper/<>c.<>9__72_0

		                                if (<>9__72_0 != 0)
                                            goto INSN_181CC51B2
                                        endif
		                                ProjectM.UI.BuildMenuMapper/<>c <>c = ProjectM.UI.BuildMenuMapper/<>c.<>9
		                                System.Comparison`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> comparison = new System.Comparison`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data>()

		                                comparison..ctor(<>c, {'<UpdateBlueprintRequirements>b__72_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                                 += 8
		                                ProjectM.UI.BuildMenuMapper/<>c.<>9 = comparison

		                                INSN_181CC51B2:

		                                localPlayer.Sort(comparison) //(Comparison`1 comparison)
		                                  = localPlayer.

		                                localPlayer.Refresh()
		                                  = localPlayer.

		                                System.Boolean boolean9 = localPlayer.TryGetHoveredEntry(local8) //(BuildMenu_StructureEntry& result)

		                                if (boolean9 == False)
                                            goto INSN_181CC5279
                                        endif
		                                  = local8.

		                                System.Boolean boolean10 = localPlayer.Contains(local8) //(T item)

		                                if (boolean10 != False)
                                            goto INSN_181CC5279
                                        endif
		                                  = local8.

		                                System.Boolean boolean11 = localPlayer.Add(local8) //(T item)

		                                INSN_181CC5279:
		                                return
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Int32 GetBuildMenuSortingOrder(ProjectM.PrefabGUID structurePrefabGuid)
		System.Int32 local2 = structurePrefabGuid.GuidHash

		ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item
		System.Int32 _SelectedTagIndex = this._SelectedTagIndex

		ProjectM.UI.BuildMenuTagBlob item2 = item.Item
		ulong local9 = 0

		if ( > local9)

		    ProjectM.UI.BuildMenuStructureBlob item3 = item2.Item
		    ulong local11 = 0

		    if ( > local11)

		        ProjectM.PrefabGUID item4 = .Item

		        [instruction error - managed method being called is null]

		        if (item4 != 0)
                    goto INSN_181CBDE01
                endif
		        local11 += 1
		    endif
            
		    local9 += 1
		endif
        
		return -1

		INSN_181CBDE01:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean StructureContainsBlueprint(ProjectM.UI.BuildMenuStructureBlob& structure, ProjectM.PrefabGUID blueprintPrefabGuid)
		System.Int32 local3 = blueprintPrefabGuid.GuidHash
		ulong local4 = 0

		if ( > local4)

		    ProjectM.PrefabGUID item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_181CC1E50
            endif
		    local4 += 1
		endif
        
		ulong local7 = 0
		return local7

		INSN_181CC1E50:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean StructureContainsBlueprint(ProjectM.UI.BuildMenuStructureBlob& structure, Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID> blueprintGuids)
		ulong local3 = 0

		if ( > local3)

		    ProjectM.PrefabGUID item = .Item

		    System.Boolean isEmpty = item.IsEmpty()

		    if (isEmpty == False)

		        System.Boolean boolean = blueprintGuids.Contains()

		        if (boolean != False)
                    goto INSN_181CC1DBB
                endif
		    endif
            
		    local3 += 1
		endif
        
		ulong local8 = 0
		return local8

		INSN_181CC1DBB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateUnlockedBlueprints(Unity.Entities.Entity localUserEntity)
		ulong local3 = 0
		ulong local4 = 0

		.Clear()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager, localUserEntity, local3) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		if (boolean != False)

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		    System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		    Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID> _UnlockedBlueprints = this._UnlockedBlueprints

		    if (_Initialized == False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.UnlockedBlueprintElement>(local3) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_181CC952F
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer = .GetBuffer<ProjectM.UnlockedBlueprintElement>()

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.UnlockedBlueprintElement item = .Item

		            if (item != 0)
		                ProjectM.PrefabGUID local27 = item.UnlockedBlueprint

		                System.Boolean boolean3 = .Add(local27) //(T item)
		            endif
                    
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local32 = 0

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>UpdateUnlockedBlueprints_LambdaJob1_entityQuery = this.<>UpdateUnlockedBlueprints_LambdaJob1_entityQuery
		        ulong local36 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled == False)
                    goto INSN_181CC92B2
                endif
		         += 8

		        INSN_181CC92B2:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>UpdateUnlockedBlueprints_LambdaJob1_profilerMarker = this.<>UpdateUnlockedBlueprints_LambdaJob1_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1>(local32, <>UpdateUnlockedBlueprints_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        System.Int64 local42 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local32) //(IntPtr markerPtr)

		        if (constant57 != 0)
                    goto INSN_181CC9546
                endif

		        if (local42 == 0)
                    goto INSN_181CC9339
                endif
		        System.UInt32 local44 = local42 - 1

		        INSN_181CC9339:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local47 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local50 = 0

		        System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled2 == False)
                    goto INSN_181CC93D8
                endif
		         += 8

		        INSN_181CC93D8:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2>(local47, <>UpdateUnlockedBlueprints_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local47) //(IntPtr markerPtr)

		        if (constant72 != 0)
                    goto INSN_181CC9551
                endif

		        [instruction error - managed method being called is null]
		    else

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		        ulong local58 = 0

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>UpdateUnlockedBlueprints_LambdaJob0_entityQuery = this.<>UpdateUnlockedBlueprints_LambdaJob0_entityQuery
		        ulong local62 = 0

		        System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled3 != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>UpdateUnlockedBlueprints_LambdaJob0_profilerMarker = this.<>UpdateUnlockedBlueprints_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0>(local58, <>UpdateUnlockedBlueprints_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local58) //(IntPtr markerPtr)

		        if (constant85 != 0)
                    goto INSN_181CC955C
                endif

		        [instruction error - managed method being called is null]
		    endif
            
		    return

		    INSN_181CC9546:

		    INSN_181CC9551:

		    INSN_181CC955C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void AddResourceCosts(Unity.Entities.Entity localPlayer, ProjectM.CastleBuilding.Placement.PlacementResult placementResult, System.Boolean buildCostsDisabled, System.Double serverTime, System.Boolean& allRequirementsMet)
		ulong local6 = 0
		ulong local8 = 0
		  = placementResult.
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		ulong local17 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local6 == 0)
		    ulong local19 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.PreviewPlacementBuff componentData = this.GetComponentData<ProjectM.PreviewPlacementBuff>(local19) //(Entity entity)
		    ulong local23 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (componentData == 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        System.Boolean has_value = placementResult.UserTeam.has_value
		        this. = constant16
		          = placementResult.
		        this.m_StatePtr = has_value
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = placementResult.TileModelsToCreate
		        this._ItemSlotDatas = constant16
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = placementResult.TileModelsToMove
		        this._InventoryContextEntriesCache = tileModelsToCreate
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = placementResult.TileModelsToBlock
		        this._BuildingCategoryData = tileModelsToMove
		        Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = placementResult.BlockReasonsPerBlockedTileModel
		        this._InputSystem = tileModelsToBlock
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = placementResult.TileModelsToDestroy
		        this. = blockReasonsPerBlockedTileModel
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach
		        this. = tileModelsToDestroy
		        Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach
		        this._BuildMenuQuery.__seqno = tileModelsToAttach
		        this._BuildMenuOperation = tileModelsToDetach

		        ProjectM.CastleBuilding.Placement.PlacementResourcesResult result = ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.GetResult()
		        System.Int32 3 = 3
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> dismantleResources = result.DismantleResources

		        Unity.Collections.NativeArray`1<TKey> keyArray = this.GetKeyArray()

		        if (keyArray > 0)
		            System.Int32 local41 = _PreviewBuffEntity.Index

		            System.Int32 item = .Item
		            ulong local43 = 0
		            ulong local44 = 0

		            [instruction error - managed method being called is null]
		            local41 = item

		            [instruction error - managed method being called is null]

		            if (item != 0)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager
		                System.Int32 local49 = _PreviewBuffEntity.Index

		                [instruction error - managed method being called is null]
		                Unity.Entities.EntityDataAccess* local50 = entityManager3.m_EntityDataAccess
		            endif
                    
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		            ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry
		            System.Int32 local54 = _PreviewBuffEntity.Index

		            System.Boolean boolean = .TryGet<ProjectM.ManagedItemData>()

		            if (boolean == False)
                        goto INSN_181CBB0AF
                    endif
		            ulong local56 = 0
		            System.Collections.Generic.List`1<ProjectM.UI.BlueprintRequirementEntry/Data> _Requirements = this._Requirements
		              = local8.

		            _Requirements.Add(local8) //(T item)

		            INSN_181CBB0AF:

		            if (local44 >= item)
                        goto INSN_181CBB0C7
                    endif

		            INSN_181CBB0C7:
		            local8 += 1
		            local8 += 4
		        endif
                
		        throw new System.MissingMethodException()

		        .Dispose()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void DoInputs(Unity.Entities.Entity hoveredEntity, ProjectM.UI.BuildMenuUtilities/ObjectEditOptions targetEditOptions, ProjectM.BuildMenuPlacementOperation placementOperation, System.Boolean hasEditingEntity, Unity.Entities.Entity editingEntity, Unity.Entities.Entity transformedEntity, System.Boolean isNewBuildingSelected, ProjectM.PrefabGUID newBuildingPrefabGUID, System.Boolean allRequirementsMet, System.Boolean lineOfSightRequirementPassed)
		ulong local11 = 0
		System.Int32 112 = 112
		ulong local15 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ulong local20 = 0

		Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem.ScrollingCombatTextEventPrefab

		System.Boolean boolean = this.TryGetLocalPlayer(local20, local11) //(Entity& localPlayer, Entity& localUser)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.AbilityBar_Client componentData = this.GetComponentData<ProjectM.AbilityBar_Client>()
		    this._BuildMenuQuery.__seqno = constant36
		    System.Int32 _Value = componentData.SimulatedData.LimitAbilityPriority._Value
		    this._BuildMenuQuery.__seqno = _Value
		    System.Double castStartTime = componentData.SimulatedData.CastStartTime
		    this._BuildMenuQuery.__seqno = castStartTime
		    ProjectM.InterruptTypes interruptTypes = componentData.SimulatedData.InterruptTypes
		    this._BuildMenuQuery.__seqno = interruptTypes
		    System.Int32 castCompletedCounter = componentData.SimulatedData.CastCompletedCounter
		    this._BuildMenuQuery.__seqno = castCompletedCounter
		    Unity.Entities.Entity _Entity = componentData.SimulatedData.CastGroup._Entity
		    this._BuildMenuQuery.__seqno = _Entity
		    System.Int32 version = componentData.SimulatedData.CastAbility._Entity.Version
		    this._BuildMenuQuery.__seqno = version
		    ProjectM.NetworkedEntity previousCastAbility = componentData.SimulatedData.PreviousCastAbility
		    this._BuildMenuQuery.__seqno = previousCastAbility
		    System.Single _Value2 = componentData.SimulatedData.CooldownModifier._Value
		    this._BuildMenuQuery.__seqno = _Value2
		    System.UInt16 _Identifier = componentData.SimulatedData.TravelCooldownModifier._Identifier
		    this._BuildMenuQuery.__seqno = _Identifier
		    ProjectM.ModifiableFloat spellCooldownModifier = componentData.SimulatedData.SpellCooldownModifier
		    this._BuildMenuQuery.__seqno = spellCooldownModifier
		    ProjectM.SequenceState castSequence = componentData.CastSequence
		    this._BuildMenuQuery.__seqno = castSequence
		    System.Int32 handledServerInterruptCounter = componentData.HandledServerInterruptCounter
		    this._BuildMenuQuery.__seqno = handledServerInterruptCounter

		    System.Boolean boolean2 = .TryGetSyncedEntity()
		endif
        
		System.Int64 local42 = 0x100000000000

		System.Boolean isInputPressed = .IsInputPressed()

		if (isInputPressed != False)
            goto INSN_181CBC631
        endif
		ulong local44 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local44, local42) //(Int32 culture, Boolean bUseUserOverride)

		[instruction error - managed method being called is null]

		if (cultureData == 0)
            goto INSN_181CBC631
        endif
		ulong local47 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.DismantleAbility>(local47) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181CBC631
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		  = entityManager3.
		this._BuildMenuQuery.__seqno = 
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		  = entityManager3.
		this._BuildMenuQuery.__seqno = 
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		  = entityManager3.
		this._BuildMenuQuery.__seqno = 
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		  = entityManager3.
		this._BuildMenuQuery.__seqno = 
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		  = entityManager3.
		this._BuildMenuQuery.__seqno = 
		  = entityManager3.
		  = entityManager3.
		this._BuildMenuQuery.__seqno = constant45
		this._BuildMenuQuery.__seqno = 
		this._BuildMenuQuery.__seqno = entityManager3

		.SetComponentData<ProjectM.AbilityBar_Client>()

		INSN_181CBC631:

		System.Boolean isInputPressed2 = .IsInputPressed()

		if (isInputPressed2 != False)
            goto INSN_181CBC756
        endif
		ulong local55 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (isInputPressed2 == False)
            goto INSN_181CBC756
        endif
		ulong local57 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.RepairAbility>(local57) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181CBC756
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		  = entityManager5.
		this._BuildMenuQuery.__seqno = 
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		  = entityManager5.
		this._BuildMenuQuery.__seqno = 
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		  = entityManager5.
		this._BuildMenuQuery.__seqno = 
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		  = entityManager5.
		this._BuildMenuQuery.__seqno = 
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		  = entityManager5.
		this._BuildMenuQuery.__seqno = 
		  = entityManager5.
		  = entityManager5.
		this._BuildMenuQuery.__seqno = constant54
		this._BuildMenuQuery.__seqno = 
		this._BuildMenuQuery.__seqno = entityManager5

		.SetComponentData<ProjectM.AbilityBar_Client>()

		INSN_181CBC756:
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		ulong local63 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (entityManager5 != 0)
            goto INSN_181CBD39C
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		ProjectM.PreviewPlacementBuff componentData2 = this.GetComponentData<ProjectM.PreviewPlacementBuff>()
		ulong local75 = 0

		if (hoveredEntity == 0)
            goto INSN_181CBC859
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = .GetComponentData<ProjectM.PrefabGUID>(scrollingCombatTextEventPrefab) //(Entity entity)

		INSN_181CBC859:
		if ("{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x778}" == local75) System.Int32 local79 = componentData3.GuidHash

		[instruction error - managed method being called is null]

		if (componentData3 == 0)
            goto INSN_181CBC8C8
        endif

		UnityEngine.Debug.LogWarning("Current building preview did not match the expected TileModel PrefabGuid!") //(Object message)
		ulong local82 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		ProjectM.PreviewPlacementBuffSystem.DestroyPreviewBuffPreview(entityManager8, local82) //(EntityManager entityManager, PreviewPlacementBuff& previewBuff)
		hoveredEntity += 1

		INSN_181CBC8C8:
		ulong local85 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		System.Boolean boolean5 = .TryGetValue(local82, local75) //(TKey key, TValue& item)

		if (boolean5 == False)
            goto INSN_181CBCA65
        endif

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean6 = this.HasComponent<ProjectM.EditableTileModel>(local75) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181CBCA65
        endif
		ulong local93 = 0

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		ProjectM.EditableTileModel componentData4 = this.GetComponentData<ProjectM.EditableTileModel>(local93) //(Entity entity)
		System.Boolean canRepair = componentData4.CanRepair

		if (canRepair == True)
            goto INSN_181CBCA38
        endif

		if (canRepair != True)
            goto INSN_181CBCA65
        endif

		INSN_181CBCA38:
		System.Boolean canRepair2 = componentData4.CanRepair

		INSN_181CBCA65:
		ulong local99 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (canRepair2 == False)
            goto INSN_181CBCABF
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		ProjectM.CastleBuilding.Placement.GetEditOptions.ForExistingEntity()

		INSN_181CBCABF:

		System.Boolean isInputDown = .IsInputDown()

		if (isInputDown == False)
            goto INSN_181CBCAF7
        endif

		INSN_181CBCAF7:

		System.Boolean isInputDown2 = .IsInputDown()

		if (isInputDown2 == False)
            goto INSN_181CBCB1E
        endif

		INSN_181CBCB1E:

		System.Boolean isInputPressed3 = .IsInputPressed()
		System.Boolean local118 = isInputPressed3 == False
		ulong local119 = 0

		System.Boolean isInputPressed4 = .IsInputPressed()
		System.Boolean local121 = isInputPressed4 == False
		ulong local122 = 0

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.PlaceTilemodelAbility>(entityManager12, local122, local119) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean7 == False)
            goto INSN_181CBCBFD
        endif

		System.Single angleFromTileRotation = ProjectM.Tiles.TileUtility.GetAngleFromTileRotation()

		INSN_181CBCBFD:

		if ( == local75)
            goto INSN_181CBCD86
        endif
		ulong local127 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		System.Boolean boolean8 = ProjectM.InventoryUtilities.TryGetInventory(entityManager13, local127, local119) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean8 == False)
            goto INSN_181CBCD86
        endif

		Unity.Entities.EntityManager entityManager14 = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem

		ProjectM.PrefabGUID value = .Value
		System.Int32 local136 = value.GuidHash

		if (value <= 0)
            goto INSN_181CBCD6B
        endif
		System.Int32 local137 = value.GuidHash

		System.Boolean boolean9 = .TryGetValue()

		if (boolean9 == False)
            goto INSN_181CBCD57
        endif

		System.Boolean boolean10 = .HasComponent<ProjectM.CastleBuilding.Items.ItemBuilding>(local75) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181CBCD57
        endif

		ProjectM.CastleBuilding.Items.ItemBuilding componentData5 = .GetComponentData<ProjectM.CastleBuilding.Items.ItemBuilding>(local75) //(Entity entity)
		ProjectM.PrefabGUID local142 = componentData5.BuildingGuid

		[instruction error - managed method being called is null]

		if (componentData5 == 0)
            goto INSN_181CBCD57
        endif

		INSN_181CBCD57:

		if (componentData5 != 0)
            goto INSN_181CBCCD0
        endif

		if (local75 >= 1)
            goto INSN_181CBCD7F
        endif

		INSN_181CBCD6B:

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_181CBCD7F:

		INSN_181CBCD86:

		System.Boolean isInputDown3 = .IsInputDown()

		if (isInputDown3 == False)
            goto INSN_181CBD01E
        endif
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu

		if (_BuildMenu.<Hovered>k__BackingField != False)
            goto INSN_181CBD01E
        endif
		ulong local150 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_BuildMenu == 0)
            goto INSN_181CBD01E
        endif
		Stunlock.Fmod.FmodEvent openSoundOld = _BuildMenu.OpenSoundOld
		Stunlock.Fmod.FmodEvent closeSoundOld = _BuildMenu.CloseSoundOld
		local136.m_value = openSoundOld
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu.BuldingStructureSelectionGroup
		local136. = closeSoundOld
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> buildingTagSelectionGroup = _BuildMenu.BuildingTagSelectionGroup
		local136. = buldingStructureSelectionGroup
		StunShared.UI.Motion2DBinding motion2DBinding = _BuildMenu.Motion2DBinding
		local136. = buildingTagSelectionGroup
		ProjectM.WeakAssetReference`1<ProjectM.UI.BuildMenuCompositionAsset> compositionAsset = _BuildMenu.CompositionAsset
		local136. = motion2DBinding
		ProjectM.UI.BuildMenu_TopStructureEntry structureEntryPrefab = _BuildMenu.StructureEntryPrefab
		local136. = compositionAsset
		ProjectM.UI.BuildMenu_CategoryEntry buildingCategoryPrefab = _BuildMenu.BuildingCategoryPrefab
		local136. = structureEntryPrefab
		ProjectM.UI.BuildMenu_TagEntry buildingTagPrefab = _BuildMenu.BuildingTagPrefab
		local136. = buildingCategoryPrefab
		UnityEngine.GameObject[] itemBuildModeHiddenUI = _BuildMenu.ItemBuildModeHiddenUI
		local136. = buildingTagPrefab
		local136. = itemBuildModeHiddenUI

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		Unity.Transforms.Translation componentData6 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData6.

		Unity.Entities.EntityManager entityManager16 = base.EntityManager

		Unity.Transforms.Rotation componentData7 = this.GetComponentData<Unity.Transforms.Rotation>()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.z

		ProjectM.Tiles.TileRotation tileRotationFromEulerY = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY()

		if (constant137 != 0)
            goto INSN_181CBCF43
        endif

		INSN_181CBCF43:

		System.Int32 length = .Length
		System.Boolean local177 = length > 0
		ulong local178 = 0

		if (constant137 != 0)
            goto INSN_181CBCF6E
        endif

		INSN_181CBCF6E:

		System.Int32 length2 = local178.Length
		System.Boolean local181 = length2 > 0

		if (entityManager14 == 0)
            goto INSN_181CBD01E
        endif

		Unity.Entities.EntityManager entityManager17 = base.EntityManager

		ProjectM.Network.NetworkId componentData8 = .GetComponentData<ProjectM.Network.NetworkId>(scrollingCombatTextEventPrefab) //(Entity entity)
		ulong local185 = 0

		Unity.Entities.EntityManager entityManager18 = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.MoveTileModelEvent>(entityManager18, local185) //(EntityManager entityManager, T eventData)

		this.ClearEditing()

		INSN_181CBD01E:
		ulong local190 = 0

		System.Boolean isInputDown4 = .IsInputDown()

		if (isInputDown4 == False)
            goto INSN_181CBD083
        endif
		ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup2 = _BuildMenu2.BuldingStructureSelectionGroup

		buldingStructureSelectionGroup2.DeselectEntry()

		this.CancelEditing()

		if ( == 0)
            goto INSN_181CBD083
        endif

		Unity.Entities.World world2 = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world2) //(World clientWorld)

		INSN_181CBD083:

		Unity.Entities.EntityManager entityManager19 = base.EntityManager
		Unity.Entities.Entity _PreviewBuffEntity2 = this._PreviewBuffEntity

		.SetComponentData<ProjectM.PreviewPlacementBuff>(_PreviewBuffEntity2, local190) //(Entity entity, T componentData)
		return
		ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		Unity.Entities.EntityManager entityManager20 = base.EntityManager

		System.Boolean boolean11 = .HasComponent<ProjectM.Network.NetworkId>()

		if (boolean11 == False)
            goto INSN_181CBD1C7
        endif

		Unity.Entities.EntityManager entityManager21 = base.EntityManager

		ProjectM.Network.NetworkId componentData9 = .GetComponentData<ProjectM.Network.NetworkId>()

		INSN_181CBD1C7:
		ulong local210 = 0

		Unity.Entities.EntityManager entityManager22 = base.EntityManager

		ProjectM.StunAnalytics.SendBuildingPlacedEvent(entityManager22, local210) //(EntityManager entityManager, PrefabGUID buildingPrefabGuid)
		ulong local213 = 0

		Unity.Entities.EntityManager entityManager23 = base.EntityManager
		ulong local215 = 0

		Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.BuildTileModelEvent>(entityManager23, local213) //(EntityManager entityManager, T eventData)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		System.Int32 local220 = componentData8.Index

		System.Boolean boolean12 = .TryGetValue(local220, local215) //(TKey key, TValue& item)

		if (boolean12 == False)
            goto INSN_181CBD31C
        endif

		Unity.Entities.EntityManager entityManager24 = base.EntityManager

		System.Boolean boolean13 = this.HasComponent<ProjectM.BlueprintData>(local215) //(Entity entity)

		if (boolean13 == False)
            goto INSN_181CBD31C
        endif
		ulong local225 = 0

		Unity.Entities.EntityManager entityManager25 = base.EntityManager

		ProjectM.BlueprintData componentData10 = this.GetComponentData<ProjectM.BlueprintData>(local225) //(Entity entity)

		INSN_181CBD31C:
		ulong local228 = 0
		ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup3 = _BuildMenu3.BuldingStructureSelectionGroup

		System.Boolean boolean14 = buldingStructureSelectionGroup3.TryGetSelectedEntry(local225) //(BuildMenu_StructureEntry& result)

		if (boolean14 == False)
            goto INSN_181CBD361
        endif

		if ( == 1)
            goto INSN_181CBD369
        endif

		INSN_181CBD361:

		if (local228 == 0)
            goto INSN_181CBD01E
        endif

		INSN_181CBD369:
		ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup4 = _BuildMenu4.BuldingStructureSelectionGroup

		buldingStructureSelectionGroup4.DeselectEntry()

		this.CancelEditing()

		INSN_181CBD39C:
		ulong local237 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (_BuildMenu4 == 0)
            goto INSN_181CBD0FE
        endif

		System.Boolean isInputDown5 = .IsInputDown()

		if (isInputDown5 == False)
            goto INSN_181CBD5D9
        endif

		Unity.Entities.EntityManager entityManager26 = base.EntityManager

		System.Boolean boolean15 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		if (boolean15 == False)
            goto INSN_181CBD435
        endif

		Unity.Collections.NativeArray`1<T> nativeArray = entityManager26.AsNativeArray()

		System.Boolean isInventoryEmpty = ProjectM.InventoryUtilities.IsInventoryEmpty()
		System.Int64 local249 = 1

		INSN_181CBD435:
		  = tileRotationFromEulerY.

		if ( != 0)
            goto INSN_181CBD4A8
        endif

		if (local249 != 0)
            goto INSN_181CBD4B0
        endif

		Unity.Entities.EntityManager entityManager27 = base.EntityManager

		ProjectM.Network.NetworkId componentData11 = .GetComponentData<ProjectM.Network.NetworkId>()

		Unity.Entities.EntityManager entityManager28 = base.EntityManager

		Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.DismantleTileModelEvent>()

		INSN_181CBD4A8:

		if (componentData11 == 0)
            goto INSN_181CBD5D9
        endif

		INSN_181CBD4B0:

		Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		  = component.

		Unity.Entities.EntityManager entityManager29 = base.EntityManager
		ProjectM.UI.BuildMenu _BuildMenu5 = this._BuildMenu

		System.String string = StunLocalization.Localization.Get()

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Boolean HasItemBuildingInInventory(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID itemBuildingType, System.Int32 stacks, System.Int32& amount)
		System.Int32 local6 = itemBuildingType.GuidHash
		System.Int32 m_Length = inventory.m_Length
		ulong local8 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = prefabLookupMap.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.Items.ItemBuilding>(local8) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.CastleBuilding.Items.ItemBuilding componentData = .GetComponentData<ProjectM.CastleBuilding.Items.ItemBuilding>(local8) //(Entity entity)
		            ProjectM.PrefabGUID local13 = componentData.BuildingGuid

		            [instruction error - managed method being called is null]

		            if (componentData != 0)
		            endif
                    
		             += 24

		            if (componentData == 0)
		            endif
                    
		            System.Boolean local14 = local8 <= 
		            return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean GetExitBuildModeWhenBuilt(ProjectM.PrefabGUID blueprintPrefabGuid)
		System.Int32 local2 = blueprintPrefabGuid.GuidHash
		ulong local3 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue(local2, local3) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.BlueprintData>(local3) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.BlueprintData componentData = .GetComponentData<ProjectM.BlueprintData>()
		        return constant17
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdatePlacementIfPrefabChanged(ProjectM.PreviewPlacementBuff& previewBuff, System.Boolean hasEditingEntity, Unity.Entities.Entity editingEntity, System.Boolean isNewBuildingSelected, ProjectM.PrefabGUID newBuildingPrefabGUID)
		ProjectM.PrefabGUID blueprintPrefabGuid = previewBuff.BlueprintPrefabGuid
		System.Int32 local7 = blueprintPrefabGuid.GuidHash

		if (hasEditingEntity != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(editingEntity) //(Entity entity)
		    System.Int32 local13 = componentData.GuidHash
		endif
        

		[instruction error - managed method being called is null]

		if ("Current building preview did not match the expected TileModel PrefabGuid!" == 0)
            goto INSN_181CC6F66
        endif

		UnityEngine.Debug.LogWarning("Current building preview did not match the expected TileModel PrefabGuid!") //(Object message)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.PreviewPlacementBuffSystem.DestroyPreviewBuffPreview(entityManager2, previewBuff) //(EntityManager entityManager, PreviewPlacementBuff& previewBuff)
		previewBuff.BlueprintPrefabGuid = 0
		hasEditingEntity += 1
		previewBuff.PlacementMode = hasEditingEntity

		INSN_181CC6F66:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void GetCanMoveRotateOrDismantle(ProjectM.PreviewPlacementBuff previewBuff, System.Boolean& canMove, System.Boolean& canRotate)
		ulong local4 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ProjectM.PrefabGUID blueprintPrefabGuid = previewBuff.BlueprintPrefabGuid
		Unity.Entities.Entity editingEntity = previewBuff.EditingEntity

		System.Boolean boolean = .TryGetValue(blueprintPrefabGuid, local4) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.EditableTileModel>(local4) //(Entity entity)

		    if (boolean2 != False)
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.EditableTileModel componentData = this.GetComponentData<ProjectM.EditableTileModel>(local13) //(Entity entity)
		        Unity.Entities.Entity editingEntity2 = previewBuff.EditingEntity

		        if (componentData != 2)

		            if (componentData != 1)
                        goto INSN_181CBDF9E
                    endif
		            canMove.m_value = componentData
		        else
		            canMove.m_value = componentData
		        endif
                
		        canRotate.m_value = componentData
		    endif
            
		    Unity.Entities.Entity editingEntity3 = previewBuff.EditingEntity
		    ulong local22 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)
                goto INSN_181CBE009
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity editingEntity4 = previewBuff.EditingEntity

		    ProjectM.CastleBuilding.Placement.GetEditOptions.ForExistingEntity()

		    INSN_181CBE009:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void CancelEditing()

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.BuildMenuPickedEntity>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(singletonEntity) //(Entity entity)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.CancelEditTileModelEvent>()

		    this.ClearEditing()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void ClearEditing()

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.BuildMenuPickedEntity>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.UI.BuildMenuPickedEntity>(singletonEntity) //(Entity entity)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .RemoveComponent<ProjectM.IsEditingTileModel>(singletonEntity) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void AddStandardPlaceCancelRotateInputContexts(ProjectM.CastleBuilding.Placement.PlacementResult& placementResult)
		  = placementResult.

		this.UpdaterPlacementErrorText(placementResult) //(PlacementResult placementResult)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache = this._InventoryContextEntriesCache
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 2 = 2
		StunLocalization.LocalizationKey lKey_PlaceStructure = _BuildMenu.LKey_PlaceStructure

		ProjectM.UI.InputContextsCollection.AddActionToCache(2, lKey_PlaceStructure, _InventoryContextEntriesCache, local13, local14) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache2 = this._InventoryContextEntriesCache
		StunLocalization.LocalizationKey lKey_ReturnStructure = _BuildMenu2.LKey_ReturnStructure

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x8000000, lKey_ReturnStructure, _InventoryContextEntriesCache2, local13, local14) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache3 = this._InventoryContextEntriesCache
		StunLocalization.LocalizationKey lKey_RotateLeft = _BuildMenu3.LKey_RotateLeft

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x1000000000, lKey_RotateLeft, _InventoryContextEntriesCache3, local13, local14) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache4 = this._InventoryContextEntriesCache
		StunLocalization.LocalizationKey lKey_RotateRight = _BuildMenu4.LKey_RotateRight

		ProjectM.UI.InputContextsCollection.AddActionToCache(0x2000000000, lKey_RotateRight, _InventoryContextEntriesCache4, local13, local14) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateInputContext(Unity.Entities.Entity localPlayer, Unity.Entities.Entity hoverTarget, System.Boolean hasEditingEntity, System.Boolean isNewBuildingSelected, System.Boolean allResourceRequirementsMet, ProjectM.CastleBuilding.Placement.PlacementResult placementResult, ProjectM.GameDataSystem gameDataSystem)
		System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache = this._InventoryContextEntriesCache
		ulong local9 = 0
		ulong local10 = 0

		_InventoryContextEntriesCache.Clear()
		System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache = this._InventoryErrorEntriesCache

		_InventoryErrorEntriesCache.Clear()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.UI.BuildMenuWallpaperOperation>()

		if ( == local10)
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		    ProjectM.UI.BuildMenu_StructureSelectionGroup buldingStructureSelectionGroup = _BuildMenu.BuldingStructureSelectionGroup
		    ulong local18 = 0

		    System.Boolean anyEntryHovered = buldingStructureSelectionGroup.AnyEntryHovered
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu

		    if (anyEntryHovered == False)
		        ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> buildingCategorySelectionGroup = _BuildMenu2.BuildingCategorySelectionGroup

		        System.Boolean boolean2 = buildingCategorySelectionGroup.TryGetHoveredEntry(local18) //(T& entry)

		        if (boolean2 != False)
		            ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu

		            if (_BuildMenu3.<Hovered>k__BackingField != local10)
		            else
		                ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		                ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> buildingTagSelectionGroup = _BuildMenu4.BuildingTagSelectionGroup

		                System.Boolean boolean3 = buildingTagSelectionGroup.TryGetHoveredEntry(local18) //(T& entry)

		                if (boolean3 != False)
		                    ProjectM.UI.BuildMenu _BuildMenu5 = this._BuildMenu

		                    if (_BuildMenu5.<Hovered>k__BackingField != local10)
		                    else

		                        if (hasEditingEntity == False)
		                            ulong local32 = 0

		                            [instruction error - managed method being called is null]
		                            ulong local33 = 0

		                            [instruction error - managed method being called is null]

		                            if (boolean3 == False)

		                                if (boolean != False)
		                                    ProjectM.UI.BuildMenu _BuildMenu6 = this._BuildMenu
		                                else

		                                    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                                    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager2, hoverTarget, local33) //(EntityManager entityManager, Entity entity, T& component)

		                                    if (boolean4 == False)
                                                goto INSN_181CC6D9F
                                            endif

		                                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                                    ProjectM.CastleBuilding.Placement.GetEditOptions.ForExistingEntity()

		                                    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		                                    ulong local46 = 0

		                                    System.Boolean boolean5 = ProjectM.PlaceTileModelSystem.VerifyCorrectOwnership(entityManager4, hoverTarget, localPlayer) //(EntityManager entityManager, Entity tileModelEntity, Entity character)

		                                    if (boolean5 != False)

		                                        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                                        System.Boolean boolean6 = ProjectM.PlaceTileModelSystem.VerifyIfNoOneIsEditing(entityManager5, hoverTarget) //(EntityManager entityManager, Entity tileModelEntity)

		                                        if (boolean6 == False)

		                                            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                            System.Boolean boolean7 = ProjectM.PlaceTileModelSystem.VerifyIfIsCurrentlyEditor(entityManager6, hoverTarget, localPlayer) //(EntityManager entityManager, Entity tileModelEntity, Entity character)

		                                            if (boolean7 == False)
		                                                ProjectM.UI.BuildMenu _BuildMenu7 = this._BuildMenu
		                                            else

		                                                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                                System.Boolean boolean8 = ProjectM.PlaceTileModelSystem.VerifyIfNotBeingDismantled(entityManager7, hoverTarget) //(EntityManager entityManager, Entity tileModelEntity)

		                                                if (boolean8 != False)

		                                                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                                    System.Boolean boolean9 = ProjectM.PlaceTileModelSystem.VerifyTileModelNotBeingDissolved(entityManager8, hoverTarget) //(EntityManager entityManager, Entity tileModelEntity)

		                                                    if (boolean9 != False)
                                                                goto INSN_181CC63E4
                                                            endif
		                                                endif
                                                        

		                                                Unity.Entities.EntityManager entityManager9 = base.EntityManager
		                                                ulong local68 = 0

		                                                System.Boolean boolean10 = ProjectM.PlaceTileModelSystem.VerifyIfIsCurrentlyEditor(entityManager9, hoverTarget, localPlayer) //(EntityManager entityManager, Entity tileModelEntity, Entity character)

		                                                if (boolean10 == False)
                                                            goto INSN_181CC69D8
                                                        endif

		                                                INSN_181CC63E4:

		                                                if (boolean != False)
                                                            goto INSN_181CC6923
                                                        endif

		                                                if ( == boolean10)
                                                            goto INSN_181CC644D
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu8 = this._BuildMenu
		                                                System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache2 = this._InventoryContextEntriesCache
		                                                StunLocalization.LocalizationKey lKey_PickupStructure = _BuildMenu8.LKey_PickupStructure

		                                                ProjectM.UI.InputContextsCollection.AddActionToCache(2, lKey_PickupStructure, _InventoryContextEntriesCache2, local68, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)

		                                                INSN_181CC644D:

		                                                if ( == _BuildMenu8)
                                                            goto INSN_181CC64AE
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu9 = this._BuildMenu
		                                                System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache3 = this._InventoryContextEntriesCache
		                                                StunLocalization.LocalizationKey lkey_RepairStructure = _BuildMenu9.Lkey_RepairStructure

		                                                ProjectM.UI.InputContextsCollection.AddActionToCache(0x8000000000000000, lkey_RepairStructure, _InventoryContextEntriesCache3, local68, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)

		                                                INSN_181CC64AE:

		                                                Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                                System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                                                if (boolean11 == False)
                                                            goto INSN_181CC6668
                                                        endif
		                                                  = boolean11.

		                                                System.Boolean boolean12 = entityManager10.TryGetValue()

		                                                if (boolean12 == False)
                                                            goto INSN_181CC6668
                                                        endif

		                                                ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()

		                                                Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                                System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.CreatedTime>()

		                                                if (boolean13 == False)
                                                            goto INSN_181CC659C
                                                        endif

		                                                INSN_181CC659C:
		                                                System.Single local86 =  * 100

		                                                if (boolean13 == True)
                                                            goto INSN_181CC6651
                                                        endif

		                                                if (boolean13 != True)
                                                            goto INSN_181CC6641
                                                        endif

		                                                if (boolean13 == True)
                                                            goto INSN_181CC6651
                                                        endif

		                                                INSN_181CC6641:

		                                                INSN_181CC6651:

		                                                ..ctor()

		                                                INSN_181CC6668:
		                                                ProjectM.UI.BuildMenu _BuildMenu10 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_DismantleStructure = _BuildMenu10.LKey_DismantleStructure

		                                                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                                                if (_BuildMenu10 == 0)
                                                            goto INSN_181CC6A2B
                                                        endif

		                                                System.Boolean isInputPressed = .IsInputPressed(0x100000000000) //(InputFlag flag)

		                                                if (isInputPressed == False)
                                                            goto INSN_181CC68EC
                                                        endif

		                                                Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                                System.Boolean boolean14 = this.HasComponent<ProjectM.ServantCoffinstation>(hoverTarget) //(Entity entity)

		                                                if (boolean14 == False)
                                                            goto INSN_181CC678E
                                                        endif
		                                                ulong local98 = 0

		                                                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                                ProjectM.ServantCoffinstation componentData = this.GetComponentData<ProjectM.ServantCoffinstation>(local98) //(Entity entity)

		                                                if (constant129 == 0)
                                                            goto INSN_181CC678E
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu11 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_ContainsServant = _BuildMenu11.LKey_ContainsServant

		                                                System.String string = StunLocalization.Localization.Get(lKey_ContainsServant, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                                System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache2 = this._InventoryErrorEntriesCache

		                                                ProjectM.UI.InputContextsCollection.AddErrorToCach(string, _InventoryErrorEntriesCache2) //(String errorText, List`1 entries)

		                                                INSN_181CC678E:

		                                                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                                                System.Boolean boolean15 = this.HasComponent<ProjectM.PrisonCell>(hoverTarget) //(Entity entity)

		                                                if (boolean15 == False)
                                                            goto INSN_181CC684C
                                                        endif
		                                                ulong local110 = 0

		                                                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                                                ProjectM.PrisonCell componentData2 = this.GetComponentData<ProjectM.PrisonCell>(local110) //(Entity entity)

		                                                Unity.Entities.Entity syncedEntityOrNull = this.GetSyncedEntityOrNull()
		                                                ulong local116 = 0

		                                                [instruction error - managed method being called is null]

		                                                [instruction error - managed method being called is null]

		                                                if (syncedEntityOrNull == 0)
                                                            goto INSN_181CC684C
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu12 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_ContainsPrisoner = _BuildMenu12.LKey_ContainsPrisoner

		                                                System.String string2 = StunLocalization.Localization.Get(lKey_ContainsPrisoner, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                                System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache3 = this._InventoryErrorEntriesCache

		                                                ProjectM.UI.InputContextsCollection.AddErrorToCach(string2, _InventoryErrorEntriesCache3) //(String errorText, List`1 entries)

		                                                INSN_181CC684C:

		                                                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                                                System.Boolean boolean16 = this.HasComponent<ProjectM.ActiveServantMission>(hoverTarget) //(Entity entity)

		                                                if (boolean16 == False)
                                                            goto INSN_181CC68EC
                                                        endif
		                                                ulong local127 = 0

		                                                Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                                                Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> buffer = .GetBuffer<ProjectM.ActiveServantMission>(local127) //(Entity entity)

		                                                System.Int32 length = .Length

		                                                if (length <= 0)
                                                            goto INSN_181CC68EC
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu13 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_ThroneHasActiveMissions = _BuildMenu13.LKey_ThroneHasActiveMissions

		                                                System.String string3 = StunLocalization.Localization.Get(lKey_ThroneHasActiveMissions, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                                System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache4 = this._InventoryErrorEntriesCache

		                                                ProjectM.UI.InputContextsCollection.AddErrorToCach(string3, _InventoryErrorEntriesCache4) //(String errorText, List`1 entries)

		                                                INSN_181CC68EC:

		                                                if (string3 == 0)
                                                            goto INSN_181CC6A2B
                                                        endif

		                                                if ( != local10)
                                                            goto INSN_181CC6A2B
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu14 = this._BuildMenu

		                                                INSN_181CC6923:
		                                                ProjectM.UI.BuildMenu _BuildMenu15 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_Wallpaper_PrimaryInputInfo = _BuildMenu15.LKey_Wallpaper_PrimaryInputInfo

		                                                ProjectM.UI.InputContextsCollection.AddActionToCache()

		                                                if (_BuildMenu15 == 2)
                                                            goto INSN_181CC69BB
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu16 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_Wallpaper_Error_SameBlueprint = _BuildMenu16.LKey_Wallpaper_Error_SameBlueprint

		                                                System.String string4 = StunLocalization.Localization.Get(lKey_Wallpaper_Error_SameBlueprint, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                                System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache5 = this._InventoryErrorEntriesCache

		                                                ProjectM.UI.InputContextsCollection.AddErrorToCach(string4, _InventoryErrorEntriesCache5) //(String errorText, List`1 entries)

		                                                INSN_181CC69BB:

		                                                if (string4 == 1)
                                                            goto INSN_181CC6A2B
                                                        endif
		                                                ProjectM.UI.BuildMenu _BuildMenu17 = this._BuildMenu

		                                                INSN_181CC69D8:
		                                                ProjectM.UI.BuildMenu _BuildMenu18 = this._BuildMenu
		                                            else
		                                                ProjectM.UI.BuildMenu _BuildMenu19 = this._BuildMenu
		                                                StunLocalization.LocalizationKey lKey_UnableToInterWithEnemyStructures = _BuildMenu19.LKey_UnableToInterWithEnemyStructures
		                                            endif
                                                    

		                                            System.String string5 = StunLocalization.Localization.Get(lKey_UnableToInterWithEnemyStructures, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                            System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache6 = this._InventoryErrorEntriesCache

		                                            ProjectM.UI.InputContextsCollection.AddErrorToCach(string5, _InventoryErrorEntriesCache6) //(String errorText, List`1 entries)

		                                            INSN_181CC6A2B:
		                                            Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		                                            ulong local160 = 0

		                                            [instruction error - managed method being called is null]

		                                            [instruction error - managed method being called is null]

		                                            if (string5 == 0)
                                                        goto INSN_181CC6AC8
                                                    endif
		                                            ulong local164 = 0

		                                            [instruction error - managed method being called is null]

		                                            [instruction error - managed method being called is null]

		                                            if (string5 == 0)
                                                        goto INSN_181CC6AC8
                                                    endif

		                                            System.Boolean isInputPressed2 = .IsInputPressed(0x100000000000) //(InputFlag flag)

		                                            if (isInputPressed2 != False)
                                                        goto INSN_181CC6ABF
                                                    endif

		                                            if (isInputPressed2 == False)
                                                        goto INSN_181CC6AC8
                                                    endif

		                                            INSN_181CC6ABF:

		                                            INSN_181CC6AC8:
		                                              = isInputPressed2.
		                                            this._InputState = constant178
		                                              = isInputPressed2.
		                                            this._InputState = 
		                                              = isInputPressed2.
		                                            this._InputState = constant178
		                                              = isInputPressed2.
		                                            this._InputState = 
		                                              = isInputPressed2.
		                                            this._InputState = constant178
		                                              = isInputPressed2.
		                                            this._InputState = 
		                                              = isInputPressed2.
		                                            this._InputState = constant178
		                                              = isInputPressed2.
		                                            this._InputState = constant178
		                                              = isInputPressed2.
		                                            this._InputState = 
		                                            this._InputState = constant178

		                                            this.UpdaterPlacementErrorText()
		                                              = isInputPressed2.
		                                            this. = constant179
		                                              = isInputPressed2.
		                                            this.m_StatePtr = 
		                                              = isInputPressed2.
		                                            this._ItemSlotDatas = constant179
		                                              = isInputPressed2.
		                                            this._InventoryContextEntriesCache = 
		                                              = isInputPressed2.
		                                            this._BuildingCategoryData = constant179
		                                              = isInputPressed2.
		                                            this._InputSystem = 
		                                              = isInputPressed2.
		                                            this. = constant179
		                                              = isInputPressed2.
		                                            this. = constant179
		                                              = isInputPressed2.
		                                            this._BuildMenuQuery.__seqno = 
		                                            this._BuildMenuOperation = constant179

		                                            this.UpdaterPlacementErrorText()
		                                            ProjectM.UI.BuildMenu _BuildMenu20 = this._BuildMenu
		                                            StunLocalization.LocalizationKey lKey_BuildStructure = _BuildMenu20.LKey_BuildStructure
		                                            System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache4 = this._InventoryContextEntriesCache
		                                            ulong local173 = 0
		                                            System.Int32 2 = 2

		                                            ProjectM.UI.InputContextsCollection.AddActionToCache(2, lKey_BuildStructure, _InventoryContextEntriesCache4, local46, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		                                            ProjectM.UI.BuildMenu _BuildMenu21 = this._BuildMenu
		                                            StunLocalization.LocalizationKey lKey_CancelBuilding = _BuildMenu21.LKey_CancelBuilding
		                                            System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache5 = this._InventoryContextEntriesCache

		                                            ProjectM.UI.InputContextsCollection.AddActionToCache(0x8000000, lKey_CancelBuilding, _InventoryContextEntriesCache5, local46, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		                                            ProjectM.UI.BuildMenu _BuildMenu22 = this._BuildMenu
		                                            StunLocalization.LocalizationKey lKey_RotateLeft = _BuildMenu22.LKey_RotateLeft
		                                            System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache6 = this._InventoryContextEntriesCache

		                                            ProjectM.UI.InputContextsCollection.AddActionToCache(0x1000000000, lKey_RotateLeft, _InventoryContextEntriesCache6, local46, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		                                            ProjectM.UI.BuildMenu _BuildMenu23 = this._BuildMenu
		                                            StunLocalization.LocalizationKey lKey_RotateRight = _BuildMenu23.LKey_RotateRight
		                                            System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache7 = this._InventoryContextEntriesCache

		                                            ProjectM.UI.InputContextsCollection.AddActionToCache(0x2000000000, lKey_RotateRight, _InventoryContextEntriesCache7, local46, local10) //(InputFlag flag, LocalizationKey actionKey, List`1 entries, Nullable`1 color, Nullable`1 value)
		                                            ProjectM.UI.BuildMenu _BuildMenu24 = this._BuildMenu
		                                            StunLocalization.LocalizationKey lKey_Wallpaper_Error_CannotAfford = _BuildMenu24.LKey_Wallpaper_Error_CannotAfford

		                                            System.String string6 = StunLocalization.Localization.Get(lKey_Wallpaper_Error_CannotAfford, True) //(LocalizationKey key, Boolean logIfNotExists)
		                                            System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache7 = this._InventoryErrorEntriesCache

		                                            ProjectM.UI.InputContextsCollection.AddErrorToCach(string6, _InventoryErrorEntriesCache7) //(String errorText, List`1 entries)
		                                        else
		                                            StunLocalization.LocalizationKey lKey_SelectStructure = _BuildMenu2.LKey_SelectStructure
		                                        endif
                                                

		                                        ProjectM.UI.InputContextsCollection.AddActionToCache()
		                                    else

		                                        this.AddStandardPlaceCancelRotateInputContexts()
		                                    endif
                                            
		                                    ProjectM.UI.BuildMenu _BuildMenu25 = this._BuildMenu
		                                    System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache8 = this._InventoryErrorEntriesCache
		                                    StunShared.UI.Motion2DInOut motion2DInOut = _BuildMenu25.Motion2DInOut
		                                    System.Boolean local196 =  > local10

		                                    StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(local196) //(Boolean show)
		                                    ProjectM.UI.BuildMenu _BuildMenu26 = this._BuildMenu
		                                    ProjectM.UI.InputContextsCollection controllerInputContexts = _BuildMenu26.ControllerInputContexts
		                                    StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		                                    System.Collections.Generic.List`1<InputContextEntry/Data> _InventoryContextEntriesCache8 = this._InventoryContextEntriesCache

		                                    entryGroup.RefreshEntries(_InventoryContextEntriesCache8) //(List`1 entryData)
		                                    ProjectM.UI.BuildMenu _BuildMenu27 = this._BuildMenu
		                                    ProjectM.UI.InputContextsCollection controllerInputContexts2 = _BuildMenu27.ControllerInputContexts
		                                    StunShared.UI.EntryGroup`2<ErrorContextEntry,ErrorContextEntry/Data> entryErrorGroup = controllerInputContexts2.EntryErrorGroup
		                                    System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache9 = this._InventoryErrorEntriesCache

		                                    entryErrorGroup.RefreshEntries(_InventoryErrorEntriesCache9) //(List`1 entryData)
		                                    return
		                                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdaterPlacementErrorText(ProjectM.CastleBuilding.Placement.PlacementResult placementResult)
		ulong local2 = 0
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.BuildMenu local5 = this._BuildMenu
		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> local6 = local5.UsedErrorTexts

		local6.Clear()
		System.Boolean local7 = placementResult.UserTeam.has_value
		local6. = constant40
		  = placementResult.
		local6._items = local7
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> local8 = placementResult.TileModelsToCreate
		local6._syncRoot = constant40
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> local9 = placementResult.TileModelsToMove
		local6. = local8
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> local10 = placementResult.TileModelsToBlock
		local6. = local9
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> local11 = placementResult.BlockReasonsPerBlockedTileModel
		local6. = local10
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local12 = placementResult.TileModelsToAttach
		local6. = local11
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> local13 = placementResult.TileModelsToDestroy
		local6. = local13
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local14 = placementResult.TileModelsToDetach
		local6. = local12
		local6. = local14

		System.Int32 local15 = .Length

		if (local15 > 0)

		    System.Int32 local16 = .Length

		    System.Int32 local17 = .Length

		    System.Int32 local18 = .Length

		    if (local18 > 0)

		        Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local19 = .GetValuesForKey()
		        ulong local20 = 0
		          = local19.



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void AddStandardBuildMenuError(StunLocalization.LocalizationKey localizationKey)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		System.Collections.Generic.List`1<StunLocalization.LocalizationKey> usedErrorTexts = _BuildMenu.UsedErrorTexts

		System.Boolean boolean = usedErrorTexts.Contains()

		if (boolean == False)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    System.Collections.Generic.List`1<StunLocalization.LocalizationKey> usedErrorTexts2 = _BuildMenu2.UsedErrorTexts

		    usedErrorTexts2.Add()

		    System.String string = StunLocalization.Localization.Get()
		    System.Collections.Generic.List`1<ErrorContextEntry/Data> _InventoryErrorEntriesCache = this._InventoryErrorEntriesCache

		    ProjectM.UI.InputContextsCollection.AddErrorToCach(string, _InventoryErrorEntriesCache) //(String errorText, List`1 entries)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdatePreviewPlacementSequences(ProjectM.CastleBuilding.Placement.PlacementResult placementResult, System.Boolean allRequirementsMet, System.Boolean lineOfSightRequirementPassed)
		ulong local4 = 0
		ulong local6 = 0
		  = placementResult.
		Unity.Entities.Entity _PreviewBuffEntity = this._PreviewBuffEntity
		ulong local15 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 == 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.PreviewPlacementBuff componentData = this.GetComponentData<ProjectM.PreviewPlacementBuff>()
		    ulong local21 = 0

		    [instruction error - managed method being called is null]
		    ulong local34 = 0

		    [instruction error - managed method being called is null]

		    if (componentData == 0)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		        System.Boolean boolean = local21.TryGetValue(componentData, local34) //(TKey key, TValue& item)

		        if (boolean != False)
		            System.Int32 3 = 3

		            ..ctor(3) //(Allocator allocator)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.NestedEntitiesHelpers.TryGetNestedEntitiesWith<ProjectM.IsPreviewingPlacement>()

		            System.Int32 length = .Length

		            if (length > 0)

		                Unity.Entities.Entity item = .Item

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>(item) //(Entity entity)
		                System.Int32 local45 = componentData2.GuidHash

		                System.Boolean boolean2 = .TryGetValue()

		                if (boolean2 != False)

		                    [instruction error - managed method being called is null]

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    Unity.Transforms.LocalToWorld componentData3 = this.GetComponentData<Unity.Transforms.LocalToWorld>()
		                      = componentData3.
		                      = componentData3.
		                      = componentData3.

		                    Unity.Mathematics.float3 position = this.Position
		                    System.Single single = position.z

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Transforms.LocalToWorld componentData4 = this.GetComponentData<Unity.Transforms.LocalToWorld>()
		                      = componentData4.
		                      = componentData4.
		                      = componentData4.

		                    Unity.Mathematics.quaternion rotation = this.Rotation

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    System.Boolean boolean3 = .HasComponent<ProjectM.PreviewPlacementSequence>(item) //(Entity entity)

		                    if (boolean3 == False)

		                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                        System.Boolean boolean4 = .AddComponentData<ProjectM.PreviewPlacementSequence>()
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    ProjectM.PreviewPlacementSequence componentData5 = this.GetComponentData<ProjectM.PreviewPlacementSequence>()
		                    System.Boolean has_value = placementResult.UserTeam.has_value
		                    System.Boolean validPlacement = componentData5.ValidPlacement
		                    this. = constant65
		                      = placementResult.
		                    this.m_StatePtr = has_value
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = placementResult.TileModelsToCreate
		                    this._ItemSlotDatas = constant65
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = placementResult.TileModelsToMove
		                    this._InventoryContextEntriesCache = tileModelsToCreate
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = placementResult.TileModelsToBlock
		                    this._BuildingCategoryData = tileModelsToMove
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = placementResult.BlockReasonsPerBlockedTileModel
		                    this._InputSystem = tileModelsToBlock
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = placementResult.TileModelsToDestroy
		                    this. = blockReasonsPerBlockedTileModel
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach
		                    this. = tileModelsToDestroy
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach
		                    this._BuildMenuQuery.__seqno = tileModelsToAttach
		                    this._BuildMenuOperation = tileModelsToDetach

		                    if (validPlacement == False)
                                goto INSN_181CC83AB
                            endif
		                    System.Boolean has_value2 = placementResult.UserTeam.has_value
		                    this. = constant67
		                      = placementResult.
		                    this.m_StatePtr = has_value2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate2 = placementResult.TileModelsToCreate
		                    this._ItemSlotDatas = constant67
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove2 = placementResult.TileModelsToMove
		                    this._InventoryContextEntriesCache = tileModelsToCreate2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock2 = placementResult.TileModelsToBlock
		                    this._BuildingCategoryData = tileModelsToMove2
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel2 = placementResult.BlockReasonsPerBlockedTileModel
		                    this._InputSystem = tileModelsToBlock2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy2 = placementResult.TileModelsToDestroy
		                    this. = blockReasonsPerBlockedTileModel2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach2 = placementResult.TileModelsToAttach
		                    this. = tileModelsToDestroy2
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach2 = placementResult.TileModelsToDetach
		                    this._BuildMenuQuery.__seqno = tileModelsToAttach2
		                    this._BuildMenuOperation = tileModelsToDetach2

		                    if (validPlacement == True)
                                goto INSN_181CC83AB
                            endif
		                    System.Boolean has_value3 = placementResult.UserTeam.has_value
		                    this. = constant69
		                      = placementResult.
		                    this.m_StatePtr = has_value3
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate3 = placementResult.TileModelsToCreate
		                    this._ItemSlotDatas = constant69
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove3 = placementResult.TileModelsToMove
		                    this._InventoryContextEntriesCache = tileModelsToCreate3
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock3 = placementResult.TileModelsToBlock
		                    this._BuildingCategoryData = tileModelsToMove3
		                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel3 = placementResult.BlockReasonsPerBlockedTileModel
		                    this._InputSystem = tileModelsToBlock3
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy3 = placementResult.TileModelsToDestroy
		                    this. = blockReasonsPerBlockedTileModel3
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach3 = placementResult.TileModelsToAttach
		                    this. = tileModelsToDestroy3
		                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach3 = placementResult.TileModelsToDetach
		                    this._BuildMenuQuery.__seqno = tileModelsToAttach3
		                    this._BuildMenuOperation = tileModelsToDetach3

		                    if (validPlacement != True)
                                goto INSN_181CC85B7
                            endif

		                    System.Int32 length2 = .Length

		                    if (length2 <= 0)
                                goto INSN_181CC85AF
                            endif
		                    ulong local96 = 0
		                      = length2.
		                    placementResult.TileModelsToMove = constant78
		                      = length2.
		                    placementResult.TileModelsToMove = tileModelsToDetach3
		                      = length2.
		                    placementResult.TileModelsToMove = constant78
		                      = length2.
		                    placementResult.TileModelsToMove = tileModelsToDetach3
		                      = length2.
		                    placementResult.TileModelsToMove = constant78
		                      = length2.
		                    placementResult.TileModelsToMove = tileModelsToDetach3
		                      = length2.
		                    placementResult.TileModelsToMove = constant78
		                      = length2.
		                    placementResult.TileModelsToMove = tileModelsToDetach3
		                      = length2.
		                    placementResult.TileModelsToMove = constant78
		                    placementResult.TileModelsToMove = tileModelsToDetach3

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    ProjectM.PrefabGUID componentData6 = .GetComponentData<ProjectM.PrefabGUID>(local96) //(Entity entity)
		                    System.Int32 local99 = componentData6.GuidHash

		                    Unity.Entities.Entity item2 = .Item

		                    [instruction error - managed method being called is null]

		                    if (item2 == 0)
                                goto INSN_181CC8384
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean5 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean5 == False)
                                goto INSN_181CC8384
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean6 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean6 == False)
                                goto INSN_181CC8384
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean7 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean7 == False)
                                goto INSN_181CC8384
                            endif

		                    System.Boolean boolean8 = ProjectM.UI.BuildMenuMapper.CompareQuaternionAsTileRotation()

		                    INSN_181CC8384:
		                    local6 += 1

		                    System.Int32 length3 = .Length

		                    INSN_181CC83AB:

		                    System.Int32 length4 = .Length

		                    if (length4 <= 0)
                                goto INSN_181CC85AF
                            endif
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                      = length4.
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant102
		                    placementResult.TileModelsToMove = length4
		                      = length4.
		                    placementResult.TileModelsToMove = constant103
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant103
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant103
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant103
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                      = length4.
		                    placementResult.TileModelsToMove = constant103
		                      = length4.
		                    placementResult.TileModelsToMove = single
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = length4

		                    [instruction error - managed method being called is null]

		                    if (length4 == 0)
                                goto INSN_181CC858B
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean9 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean9 == False)
                                goto INSN_181CC858B
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean10 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean10 == False)
                                goto INSN_181CC858B
                            endif
		                    System.Int32 6 = 6

		                    System.Boolean boolean11 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		                    if (boolean11 == False)
                                goto INSN_181CC858B
                            endif

		                    System.Boolean boolean12 = ProjectM.UI.BuildMenuMapper.CompareQuaternionAsTileRotation()

		                    INSN_181CC858B:
		                    local6 += 1

		                    System.Int32 length5 = .Length

		                    INSN_181CC85AF:
		                    ulong local122 = 0

		                    INSN_181CC85B7:
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = single
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = single
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = single
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = single
		                    placementResult.TileModelsToMove = constant103
		                    placementResult.TileModelsToMove = single

		                    if (local122 != )
                                goto INSN_181CC8676
                            endif

		                    System.Boolean isEmpty = .IsEmpty

		                    if (isEmpty == False)
                                goto INSN_181CC8754
                            endif

		                    INSN_181CC8676:

		                    Unity.Entities.EntityManager entityManager10 = .EntityManager

		                    System.Boolean boolean13 = .Exists(local4) //(Entity entity)

		                    if (boolean13 == False)
                                goto INSN_181CC86B8
                            endif

		                    Unity.Entities.EntityManager entityManager11 = .EntityManager
		                    ulong local132 = 0

		                    ProjectM.Shared.DestroyUtility.Destroy(entityManager11, local4, local132) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                    INSN_181CC86B8:
		                    ulong local133 = 0

		                    System.Int64 workingSet = System.Environment.WorkingSet

		                    [instruction error - managed method being called is null]

		                    if (workingSet == constant122)
                                goto INSN_181CC8701
                            endif

		                    UnityEngine.Debug.LogError("Trying to create a Preview Sequence but PreviewPlacementBuff.Target to be set in CharacterEntity slot does not exist!") //(Object message)

		                    INSN_181CC8701:

		                    Unity.Entities.EntityManager entityManager12 = .EntityManager

		                    ProjectM.PreviewPlacementSequence previewPlacementSequence = .CreatePreviewSequence()
		                    System.Boolean validPlacement2 = previewPlacementSequence.ValidPlacement

		                    INSN_181CC8754:

		                    Unity.Entities.EntityManager entityManager13 = .EntityManager

		                    .SetComponentData<ProjectM.PreviewPlacementSequence>()
		                endif
                        
		                local6 += 1

		                System.Int32 length6 = .Length
		            endif
                    

		            .Dispose()

		            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		            .SetComponentData<ProjectM.PreviewPlacementBuff>()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Boolean CompareQuaternionAsTileRotation(Unity.Mathematics.quaternion rotationA, Unity.Mathematics.quaternion rotationB)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.z

		ProjectM.Tiles.TileRotation tileRotationFromEulerY = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles2 = .eulerAngles
		System.Single single2 = eulerAngles2.y

		ProjectM.Tiles.TileRotation tileRotationFromEulerY2 = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY(single2) //(Single eulerY)
		System.Boolean local19 = tileRotationFromEulerY == tileRotationFromEulerY2
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Boolean Float4AlmostEquals(Unity.Mathematics.float4 valueA, Unity.Mathematics.float4 valueB, System.Int32 decimals)

		System.Boolean boolean = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		if (boolean != False)
		    System.Single single = valueB.y
		    System.Single single2 = valueA.y

		    System.Boolean boolean2 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals(single2, single, decimals) //(Single valueA, Single valueB, Int32 decimals)

		    if (boolean2 != False)
		        System.Single single3 = valueB.z
		        System.Single single4 = valueA.z

		        System.Boolean boolean3 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals(single4, single3, decimals) //(Single valueA, Single valueB, Int32 decimals)

		        if (boolean3 != False)
		            System.Single single5 = valueB.w
		            System.Single single6 = valueA.w

		            System.Boolean boolean4 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals(single6, single5, decimals) //(Single valueA, Single valueB, Int32 decimals)
		            return boolean4
		        endif
                
		        ulong local17 = 0
		        return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Boolean Float3AlmostEquals(Unity.Mathematics.float3 valueA, Unity.Mathematics.float3 valueB, System.Int32 decimals)
		System.Single single = valueA.z
		System.Single single2 = valueB.z

		System.Boolean boolean = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals()

		if (boolean != False)
		    System.Single single3 = valueA.z
		    System.Single single4 = valueB.y
		    System.Single single5 = valueA.y
		    System.Single single6 = valueB.z

		    System.Boolean boolean2 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals(single5, single4, decimals) //(Single valueA, Single valueB, Int32 decimals)

		    if (boolean2 != False)
		        System.Single single7 = valueA.z
		        System.Single single8 = valueB.z

		        System.Boolean boolean3 = ProjectM.UI.BuildMenuMapper.FloatAlmostEquals(single7, single8, decimals) //(Single valueA, Single valueB, Int32 decimals)
		        return boolean3
		    endif
            
		    ulong local17 = 0
		    return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Boolean FloatAlmostEquals(System.Single valueA, System.Single valueB, System.Int32 decimals)
		ulong local3 = 0

		System.Double double = System.Math.Round(local3, decimals) //(Double value, Int32 digits)
		ulong local7 = 0

		System.Double double2 = System.Math.Round(local7, decimals) //(Double value, Int32 digits)
		return True
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateBuildingCategories()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data> _BuildingCategoryData = this._BuildingCategoryData
		ulong local2 = 0
		ulong local3 = 0

		_BuildingCategoryData.Clear()

		ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()

		if ( > local3)

		    ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item

		    System.Boolean boolean = this.ShouldShowCategory(item) //(BuildMenuCategoryBlob& category)

		    if (boolean != False)

		        System.Boolean boolean2 = this.TryGetManagedCategoryData(local3, local3) //(Int32 categoryIndex, ManagedBuildMenuCategoryData& result)

		        if (boolean2 != False)

		            System.Boolean boolean3 = this.ShouldHighlightButton(item) //(BuildMenuCategoryBlob& category)
		            System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data> _BuildingCategoryData2 = this._BuildingCategoryData
		            ulong local14 = 0
		              = local3.
		              = local3.
		            System.Boolean local15 = this._SelectedCategoryIndex == local3

		            _BuildingCategoryData2.Add(local14) //(T item)
		        endif
                
		        local3 += 1
		    endif
            
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> buildingCategorySelectionGroup = _BuildMenu.BuildingCategorySelectionGroup
		    ulong local18 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data> _BuildingCategoryData3 = this._BuildingCategoryData

		    buildingCategorySelectionGroup.Refresh(_BuildingCategoryData3, local18) //(List`1 entries, Boolean selectOnMouseDown)
		    ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu
		    UnityEngine.UI.GridLayoutGroup buildingCategoryParent = _BuildMenu2.BuildingCategoryParent

		    UnityEngine.GameObject gameObject = buildingCategoryParent.gameObject
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data> _BuildingCategoryData4 = this._BuildingCategoryData
		    System.Boolean local25 =  <= 1

		    StunShared.UI.UIHelper.SetActive(gameObject, local25) //(GameObject gameObject, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean ShouldShowCategory(ProjectM.UI.BuildMenuCategoryBlob& category)
		ulong local2 = 0

		if ( > local2)
		    ulong local3 = 0

		    ProjectM.UI.BuildMenuTagBlob item = category.Item

		    if ( > local3)

		        ProjectM.UI.BuildMenuTagBlob item2 = category.Item

		        ProjectM.UI.BuildMenuStructureBlob item3 = item2.Item
		        Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID> _UnlockedBlueprints = this._UnlockedBlueprints

		        System.Boolean boolean = this.StructureContainsBlueprint(item3, _UnlockedBlueprints) //(BuildMenuStructureBlob& structure, NativeHashSet`1 blueprintGuids)

		        if (boolean != False)
                    goto INSN_181CC1B0C
                endif
		        local3 += 1

		        ProjectM.UI.BuildMenuTagBlob item4 = category.Item
		    endif
            
		    local2 += 1
		endif
        
		ulong local11 = 0
		return local11

		INSN_181CC1B0C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void UpdateBuildingTags()
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data> _BuildingTagData = this._BuildingTagData
		ulong local2 = 0
		ulong local3 = 0

		_BuildingTagData.Clear()

		ProjectM.UI.BuildMenuCompositionBlob compositionBlob = this.GetCompositionBlob()
		System.Int32 _SelectedCategoryIndex = this._SelectedCategoryIndex

		ProjectM.UI.BuildMenuCategoryBlob item = compositionBlob.Item

		if ( > local3)

		    ProjectM.UI.BuildMenuTagBlob item2 = item.Item

		    System.Boolean boolean = this.ShouldShowTag(item2) //(BuildMenuTagBlob& tag)

		    if (boolean != False)
		        System.Int32 _SelectedCategoryIndex2 = this._SelectedCategoryIndex

		        System.Boolean boolean2 = this.TryGetManagedTagData(_SelectedCategoryIndex2, local3, local3) //(Int32 categoryIndex, Int32 tagIndex, ManagedBuildMenuTagData& result)

		        if (boolean2 != False)

		            System.Boolean boolean3 = this.ShouldHighlightButton(item2) //(BuildMenuTagBlob& tag)
		            System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data> _BuildingTagData2 = this._BuildingTagData
		            ulong local16 = 0
		              = local3.
		              = local3.
		            System.Boolean local17 = this._SelectedTagIndex == local3

		            _BuildingTagData2.Add(local16) //(T item)
		        endif
                
		        local3 += 1
		    endif
            
		    ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> buildingTagSelectionGroup = _BuildMenu.BuildingTagSelectionGroup
		    ulong local20 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data> _BuildingTagData3 = this._BuildingTagData

		    buildingTagSelectionGroup.Refresh(_BuildingTagData3, local20) //(List`1 entries, Boolean selectOnMouseDown)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean ShouldShowTag(ProjectM.UI.BuildMenuTagBlob& tag)
		ulong local2 = 0

		if ( > local2)

		    ProjectM.UI.BuildMenuStructureBlob item = tag.Item
		    Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID> _UnlockedBlueprints = this._UnlockedBlueprints

		    System.Boolean boolean = this.StructureContainsBlueprint(item, _UnlockedBlueprints) //(BuildMenuStructureBlob& structure, NativeHashSet`1 blueprintGuids)

		    if (boolean != False)
                goto INSN_181CC1B9E
            endif
		    local2 += 1
		endif
        
		ulong local7 = 0
		return local7

		INSN_181CC1B9E:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean ShouldHighlightButton(ProjectM.UI.BuildMenuTagBlob& tag)
		ulong local2 = 0

		if ( > local2)

		    ProjectM.UI.BuildMenuStructureBlob item = tag.Item
		    ulong local4 = 0

		    if ( > local4)

		        ProjectM.PrefabGUID item2 = .Item

		        System.Boolean boolean = .Contains()

		        if (boolean != False)

		            System.Boolean boolean2 = .Contains()

		            if (boolean2 == False)
                        goto INSN_181CC19F5
                    endif
		        endif
                
		        local4 += 1
		    endif
            
		    local2 += 1
		endif
        
		ulong local8 = 0
		return local8

		INSN_181CC19F5:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Boolean ShouldHighlightButton(ProjectM.UI.BuildMenuCategoryBlob& category)
		ulong local2 = 0

		if ( > local2)

		    ProjectM.UI.BuildMenuTagBlob item = category.Item

		    System.Boolean boolean = this.ShouldHighlightButton(item) //(BuildMenuTagBlob& tag)

		    if (boolean != False)
                goto INSN_181CC18C0
            endif
		    local2 += 1
		endif
        
		ulong local6 = 0
		return local6

		INSN_181CC18C0:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void TryStartBuildingFromInventoryItem(ProjectM.PrefabGUID itemId)
		System.Int32 local2 = itemId.GuidHash
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		if (_PrefabCollectionSystem == 0)

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    this._PrefabCollectionSystem = existingSystem
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		endif
        
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .TryGetValue(local2, local4) //(TKey key, TValue& item)

		if (boolean == False)
            goto INSN_181CC3681
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.CastleBuilding.Items.ItemBuilding componentData = .GetComponentData<ProjectM.CastleBuilding.Items.ItemBuilding>(local4) //(Entity entity)
		ProjectM.PrefabGUID local15 = componentData.BuildingGuid

		..ctor(local15) //(T value)
		ProjectM.UI.BuildMenu _BuildMenu = this._BuildMenu
		this._BuildingFromInventoryItem = local4
		ulong local18 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_BuildMenu, local18) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181CC3648
        endif
		ProjectM.UI.BuildMenu _BuildMenu2 = this._BuildMenu

		_BuildMenu2.SetInventoryItemBuildMode(True) //(Boolean newValue)
		ProjectM.UI.BuildMenu _BuildMenu3 = this._BuildMenu
		UnityEngine.GameObject[] itemBuildModeHiddenUI = _BuildMenu3.ItemBuildModeHiddenUI

		if (local4 >= itemBuildModeHiddenUI.Length)
            goto INSN_181CC3648
        endif
		UnityEngine.GameObject[] itemBuildModeHiddenUI2 = _BuildMenu3.ItemBuildModeHiddenUI
		ulong local26 = 0
		UnityEngine.GameObject gameObject = itemBuildModeHiddenUI2[local4]

		StunShared.UI.UIHelper.SetActive(gameObject, local26) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.BuildMenu _BuildMenu4 = this._BuildMenu
		local4 += 1

		INSN_181CC3648:

		..ctor()

		Unity.Entities.World world2 = base.World

		ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.CharacterMenu/InitData>(world2, 1, local4) //(World clientWorld, HUDMenuType menu, Nullable`1 initData)

		INSN_181CC3681:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this._AddedItemHashes = list
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data>()

		list2..ctor()
		this._ItemSlotDatas = list2
		System.Collections.Generic.List`1<ProjectM.UI.BlueprintRequirementEntry/Data> list3 = new System.Collections.Generic.List`1<ProjectM.UI.BlueprintRequirementEntry/Data>()

		list3..ctor()
		this._Requirements = list3
		System.Collections.Generic.List`1<InputContextEntry/Data> list4 = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list4..ctor()
		this._InventoryContextEntriesCache = list4
		System.Collections.Generic.List`1<ErrorContextEntry/Data> list5 = new System.Collections.Generic.List`1<ErrorContextEntry/Data>()

		list5..ctor()
		this._InventoryErrorEntriesCache = list5
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data> list6 = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data>()

		list6..ctor()
		this._BuildingCategoryData = list6
		System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data> list7 = new System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data>()

		list7..ctor()
		this._BuildingTagData = list7
		ulong local8 = 0

		[instruction error - managed method being called is null]
		this._PreviewBuffEntity = list7

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperation>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>TempUpdatePick_LambdaJob0_entityQuery = constant52
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant58 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TempUpdatePick_LambdaJob0", {'constant58' (constant value of type System.UInt16)}, local14, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TempUpdatePick_LambdaJob0_profilerMarker = intPtr
		System.Int64 local18 = 1
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local19[0] = entityQueryDesc2
		System.Int64 local22 = 1
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenu>()
		local23[0] = componentType3
		entityQueryDesc2.All = local23

		[instruction error - managed method being called is null]
		this.<>TryFindBuildMenu_LambdaJob0_entityQuery = constant74
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local28 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local28, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant80 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryFindBuildMenu_LambdaJob0", {'constant80' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryFindBuildMenu_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobRunWithoutJobSystemDelegate..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequestWithDebug.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant86 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DoPlacementRequestWithDebug", {'constant86' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DoPlacementRequestWithDebug_profilerMarker = intPtr3
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobRunWithoutJobSystemDelegate2..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		ulong local44 = 0
		ulong local45 = 0
		System.Int32 constant96 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DoPlacementRequest", {'constant96' (constant value of type System.UInt16)}, local44, local45) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DoPlacementRequest_profilerMarker = intPtr4
		System.Int64 local47 = 1
		Unity.Entities.EntityQueryDesc[] local48 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local48[0] = entityQueryDesc3
		System.Int64 local51 = 3
		Unity.Entities.ComponentType[] local52 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local52[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local52[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PrefabGUID>()
		local52[2] = componentType6
		entityQueryDesc3.All = local52

		[instruction error - managed method being called is null]
		this.<>UpdateUnlockedBlueprints_LambdaJob0_entityQuery = constant118
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local59 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local59, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local63 = 0
		ulong local64 = 0
		System.Int32 constant128 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUnlockedBlueprints_LambdaJob0", {'constant128' (constant value of type System.UInt16)}, local63, local64) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUnlockedBlueprints_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local66 = 1
		Unity.Entities.EntityQueryDesc[] local67 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local67[0] = entityQueryDesc4
		System.Int64 local70 = 3
		Unity.Entities.ComponentType[] local71 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local71[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local71[1] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local71[2] = componentType9
		entityQueryDesc4.All = local71

		[instruction error - managed method being called is null]
		this.<>UpdateUnlockedBlueprints_LambdaJob1_entityQuery = constant150
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local78 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local78, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local82 = 0
		ulong local83 = 0
		System.Int32 constant160 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUnlockedBlueprints_LambdaJob1", {'constant160' (constant value of type System.UInt16)}, local82, local83) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUnlockedBlueprints_LambdaJob1_profilerMarker = intPtr6
		System.Int64 local85 = 1
		Unity.Entities.EntityQueryDesc[] local86 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local86[0] = entityQueryDesc5
		System.Int64 local89 = 3
		Unity.Entities.ComponentType[] local90 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local90[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local90[1] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionDependencyElement>()
		local90[2] = componentType12
		entityQueryDesc5.All = local90

		[instruction error - managed method being called is null]
		this.<>UpdateUnlockedBlueprints_LambdaJob2_entityQuery = constant182
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local97 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local97, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local101 = 0
		ulong local102 = 0
		System.Int32 constant192 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUnlockedBlueprints_LambdaJob2", {'constant192' (constant value of type System.UInt16)}, local101, local102) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUnlockedBlueprints_LambdaJob2_profilerMarker = intPtr7
		System.Int64 local104 = 1
		Unity.Entities.ComponentType[] local105 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local105[0] = componentType13

		[instruction error - managed method being called is null]
		System.Int64 local108 = 1
		this._SingletonEntityQuery_LocalUser_10 = constant197
		Unity.Entities.ComponentType[] local109 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local109[0] = componentType14

		[instruction error - managed method being called is null]
		System.Int64 local112 = 1
		this._SingletonEntityQuery_ServerTime_11 = constant202
		Unity.Entities.ComponentType[] local113 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BuildMenuPickedEntity>()
		local113[0] = componentType15

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_BuildMenuPickedEntity_12 = constant210
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTempUpdatePick_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenuWallpaperOperation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryFindBuildMenu_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BuildMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionDependencyElement>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Void Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_000005C7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Void Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0_RunWithoutJobSystem_000005CE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Void Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1_RunWithoutJobSystem_000005D7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper
	static System.Void Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2_RunWithoutJobSystem_000005E0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


