Type: ActionWheelSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> list = new System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData>()

		list..ctor()
		this._ActionWheelDataList = list
		System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> list2 = new System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData>()

		list2..ctor()
		this._EmoteWheelDataList = list2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 517) //(IInputContext inputContext, World contextOwner, Int32 order)
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UICanvasBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local5[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.ActionWheel _ActionWheel = this._ActionWheel
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ActionWheel, local6) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant14 != 0)
                goto INSN_1825590B0
            endif

		    if (local18 != 0)
		        System.UInt32 local20 = local18 - 1
		    endif
            
		    ProjectM.UI.ActionWheel _EmoteWheel = this._EmoteWheel
		    ulong local23 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_EmoteWheel, local23) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182559094
            endif

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob1_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant28 != 0)
                goto INSN_1825590BB
            endif

		    INSN_182559094:
		    return

		    INSN_1825590B0:

		    INSN_1825590BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ProjectM.UI.ActionWheel _ActionWheel = this._ActionWheel
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ActionWheel, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ActionWheel _EmoteWheel = this._EmoteWheel
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_EmoteWheel, local10) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1825569FC
            endif
		endif
        
		ProjectM.UI.ActionWheel _ActionWheel2 = this._ActionWheel
		ulong local14 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_ActionWheel2, local14) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_18255699F
        endif
		ProjectM.UI.ActionWheel _ActionWheel3 = this._ActionWheel
		UnityEngine.GameObject parent = _ActionWheel3.Parent

		System.Boolean activeSelf = parent.activeSelf

		if (activeSelf != False)
            goto INSN_1825569EF
        endif

		INSN_18255699F:
		ProjectM.UI.ActionWheel _EmoteWheel2 = this._EmoteWheel
		ulong local22 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_EmoteWheel2, local22) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1825569FC
        endif
		ProjectM.UI.ActionWheel _EmoteWheel3 = this._EmoteWheel
		UnityEngine.GameObject parent2 = _EmoteWheel3.Parent

		System.Boolean activeSelf2 = parent2.activeSelf

		if (activeSelf2 == False)
            goto INSN_1825569FC
        endif

		INSN_1825569EF:

		INSN_1825569FC:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.ActionWheel _ActionWheel = this._ActionWheel
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ActionWheel, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.ActionWheel _EmoteWheel = this._EmoteWheel
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_EmoteWheel, local11) //(Object x, Object y)

		    if (boolean2 == False)

		        Unity.Entities.World world = base.World

		        ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(world) //(World clientWorld)

		        if (currentMenu != 0)
                    goto INSN_1825583B0
                endif
		        ulong local17 = 0

		        System.Boolean isInputDown = inputState.IsInputDown(0x40000000000000) //(InputFlag flag)

		        if (isInputDown == False)
		            System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> _ActionWheelDataList = this._ActionWheelDataList

		            if ( > local3)

		                System.Boolean isInputUp = inputState.IsInputUp(0x40000000000000) //(InputFlag flag)

		                if (isInputUp == False)

		                    System.Boolean isInputUp2 = inputState.IsInputUp(0x80000000) //(InputFlag flag)

		                    if (isInputUp2 == False)
                                goto INSN_182557011
                            endif
		                endif
                        
		                ProjectM.UI.ActionWheel _ActionWheel2 = this._ActionWheel
		                ProjectM.UI.ActionWheelPart SelectedPart = _ActionWheel2.<SelectedPart>k__BackingField
		                ulong local28 = 0

		                System.Boolean boolean3 = UnityEngine.Object.op_Inequality(SelectedPart, local28) //(Object x, Object y)

		                if (boolean3 == False)
                            goto INSN_182557011
                        endif
		                ProjectM.UI.ActionWheel _ActionWheel3 = this._ActionWheel
		                ProjectM.UI.ActionWheelPart SelectedPart2 = _ActionWheel3.<SelectedPart>k__BackingField
		                ProjectM.PrefabGUID PrefabGUID = SelectedPart2.<PrefabGUID>k__BackingField
		                ulong local33 = 0

		                System.Int64 workingSet = System.Environment.WorkingSet
		                System.Int32 local36 = PrefabGUID.GuidHash

		                [instruction error - managed method being called is null]

		                if (workingSet == constant54)
                            goto INSN_182557011
                        endif
		                ProjectM.UI.ActionWheel _ActionWheel4 = this._ActionWheel
		                ProjectM.UI.ActionWheelPart SelectedPart3 = _ActionWheel4.<SelectedPart>k__BackingField

		                if (SelectedPart3.<Unlocked>k__BackingField == local3)
                            goto INSN_182557011
                        endif
		                ulong local39 = 0
		                ProjectM.UI.ActionWheelData/ActionType type = SelectedPart3.Type
		                ProjectM.PrefabGUID PrefabGUID2 = SelectedPart3.<PrefabGUID>k__BackingField

		                this.DoAction(PrefabGUID2, type, local39) //(PrefabGUID prefabGUID, ActionType actionType, Boolean exitOnSameForm)
		            else

		                INSN_182557011:
		                ProjectM.UI.ActionWheel _ActionWheel5 = this._ActionWheel
		                UnityEngine.GameObject parent = _ActionWheel5.Parent

		                System.Boolean activeSelf = parent.activeSelf

		                if (activeSelf != False)

		                    System.Boolean isInputUp3 = inputState.IsInputUp(0x40000000000000) //(InputFlag flag)

		                    if (isInputUp3 != False)
                                goto INSN_182557061
                            endif

		                    System.Boolean isInputUp4 = inputState.IsInputUp(0x80000000) //(InputFlag flag)

		                    if (isInputUp4 != False)

		                        INSN_182557061:
		                        ProjectM.UI.ActionWheel _ActionWheel6 = this._ActionWheel
		                        ProjectM.UI.ActionWheelPart SelectedPart4 = _ActionWheel6.<SelectedPart>k__BackingField
		                        ulong local53 = 0

		                        System.Boolean boolean4 = UnityEngine.Object.op_Equality(SelectedPart4, local53) //(Object x, Object y)

		                        if (boolean4 != False)

		                            System.Boolean boolean5 = base.HasSingleton<ProjectM.Network.LocalUser>()

		                            if (boolean5 == False)
                                        goto INSN_18255720D
                                    endif

		                            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		                            Unity.Entities.EntityManager entityManager = base.EntityManager

		                            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>(entityManager, singletonEntity, local4) //(EntityManager entityManager, Entity entity, T& component)

		                            if (boolean6 == False)
                                        goto INSN_18255720D
                                    endif

		                            System.Boolean boolean7 = .TryGetSyncedEntity(local3) //(Entity& entity)

		                            if (boolean7 == False)
                                        goto INSN_18255720D
                                    endif

		                            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                            System.Boolean boolean8 = .HasComponent<ProjectM.CanFly>(local3) //(Entity entity)

		                            if (boolean8 == False)
                                        goto INSN_18255720D
                                    endif

		                            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                            ProjectM.CanFly componentData = .GetComponentData<ProjectM.CanFly>()
		                            ProjectM.ModifiableFloat heightAboveObstacle = componentData.HeightAboveObstacle
		                            System.Boolean flipY = componentData.ProximitySpeedModifier.FlipY
		                            System.Single verticalAcceleration = componentData.VerticalAcceleration

		                            System.Boolean boolean9 = ProjectM.ModifiableBool.op_Implicit()

		                            if (boolean9 == False)
                                        goto INSN_18255720D
                                    endif
		                            ProjectM.UI.ActionWheel _ActionWheel7 = this._ActionWheel
		                            ProjectM.PrefabGuidComponent batLanding = _ActionWheel7.BatLanding

		                            System.Int32 count = batLanding.Count
		                            System.Int32 1 = 1

		                            this.DoAction()

		                            INSN_18255720D:
		                            ProjectM.UI.ActionWheel _ActionWheel8 = this._ActionWheel
		                            ProjectM.PrefabGuidComponent shapeshift_NormalForm = _ActionWheel8.Shapeshift_NormalForm
		                        endif
                                

		                        Unity.Entities.World world2 = base.World

		                        ProjectM.GameDataSystem existingSystem = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		                        System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> _ActionWheelDataList2 = this._ActionWheelDataList

		                        _ActionWheelDataList2.Clear()

		                        Unity.Entities.World world3 = base.World

		                        ProjectM.PrefabCollectionSystem existingSystem2 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		                        System.Boolean boolean10 = base.HasSingleton<ProjectM.Network.LocalUser>()

		                        if (boolean10 == False)
                                    goto INSN_1825576D1
                                endif

		                        Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		                        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                        System.Boolean boolean11 = .HasComponent<ProjectM.ShapeshiftAbility>(singletonEntity2) //(Entity entity)

		                        if (boolean11 == False)
                                    goto INSN_1825576D1
                                endif

		                        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                        System.Boolean boolean12 = .HasComponent<ProjectM.Controller>(singletonEntity2) //(Entity entity)

		                        if (boolean12 == False)
                                    goto INSN_1825576D1
                                endif

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        System.Boolean boolean13 = .HasComponent<ProjectM.Network.User>(singletonEntity2) //(Entity entity)

		                        if (boolean13 == False)
                                    goto INSN_1825576D1
                                endif

		                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                        ProjectM.Controller componentData2 = .GetComponentData<ProjectM.Controller>()
		                        System.Int32 version = componentData2.PreviouslyControlled.Version

		                        System.Boolean boolean14 = .TryGetSyncedEntity(local3) //(Entity& entity)

		                        if (boolean14 == False)
                                    goto INSN_18255742E
                                endif

		                        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                        System.Boolean boolean15 = .HasComponent<ProjectM.Mounter>(local3) //(Entity entity)

		                        if (boolean15 == False)
                                    goto INSN_18255742E
                                endif

		                        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                        ProjectM.Mounter componentData3 = .GetComponentData<ProjectM.Mounter>()
		                        ulong local115 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        INSN_18255742E:

		                        ..ctor(2) //(Allocator allocator)

		                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                        ProjectM.ProgressionUtility.GetMappedShapeshiftAbilities(local4, entityManager10, singletonEntity2, existingSystem) //(NativeList`1& output, EntityManager entityManager, Entity userEntity, GameDataSystem gameDataSystem)

		                        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                        System.Boolean boolean16 = .MoveNext()

		                        if (boolean16 == False)
                                    goto INSN_182557648
                                endif

		                        ProjectM.PrefabGUID current = .Current
		                        System.Int32 local125 = current.GuidHash

		                        ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry

		                        System.Boolean boolean17 = .TryGet<ProjectM.ManagedAbilityGroupData>()

		                        if (boolean17 == False)
                                    goto INSN_1825574C0
                                endif
		                        ulong local129 = 0
		                          = local3.
		                          = local3.

		                        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                        System.Boolean boolean18 = ProjectM.ProgressionUtility.HasUnlockedShapeshift()
		                        System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> _ActionWheelDataList3 = this._ActionWheelDataList

		                        _ActionWheelDataList3.Add(local3) //(T item)

		                        INSN_182557648:
		                        local3 += 1
		                        ulong local137 = 0

		                        .Dispose()

		                        if (local3 != 0)
                                    goto INSN_18255845D
                                endif

		                        if (local3 == 0)
                                    goto INSN_18255799B
                                endif
		                        System.Int32 -1 = 4294967295

		                        if ( != 751)
                                    goto INSN_18255799B
                                endif

		                        INSN_1825576D1:

		                        if ( == 0)
                                    goto INSN_182557727
                                endif

		                        .Clear()
		                        System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> _ActionWheelDataList4 = this._ActionWheelDataList

		                        INSN_182557727:

		                        if ( <= 0)
                                    goto INSN_18255774E
                                endif

		                        this.GenerateWheel(_ActionWheelDataList4) //(List`1 actionList)

		                        INSN_18255774E:
		                    endif
                            

		                    System.Boolean isInputDown2 = .IsInputDown(0x4000000) //(InputFlag flag)

		                    if (isInputDown2 != False)
                                goto INSN_182557A22
                            endif
		                      = isInputDown2.

		                    System.Boolean activeSelf2 = .activeSelf

		                    if (activeSelf2 != False)
                                goto INSN_18255789F
                            endif

		                    if ( <= 0)
                                goto INSN_18255789F
                            endif

		                    System.Boolean isInputUp5 = .IsInputUp(0x4000000) //(InputFlag flag)

		                    if (isInputUp5 != False)
                                goto INSN_1825577D5
                            endif

		                    System.Boolean isInputUp6 = .IsInputUp(0x80000000) //(InputFlag flag)

		                    if (isInputUp6 == False)
                                goto INSN_18255789F
                            endif

		                    INSN_1825577D5:
		                      = isInputUp6.

		                    System.Boolean boolean19 = UnityEngine.Object.op_Inequality()

		                    if (boolean19 == False)
                                goto INSN_18255789F
                            endif
		                      = boolean19.
		                      = local125.
		                    ulong local152 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (boolean19 == False)
                                goto INSN_18255789F
                            endif
		                      = local125.

		                    if ( == 0)
                                goto INSN_18255789F
                            endif
		                      = boolean19.
		                      = boolean19.

		                    .DoAction()

		                    INSN_18255789F:

		                    System.Boolean isInputPressed = .IsInputPressed(0x200000000000000) //(InputFlag flag)

		                    if (isInputPressed == False)
                                goto INSN_182557FF6
                            endif

		                    Unity.Entities.World world4 = .World

		                    ProjectM.GameDataSystem existingSystem3 = world4.GetExistingSystem<ProjectM.GameDataSystem>()

		                    ..ctor(2) //(Allocator allocator)

		                    Unity.Entities.EntityManager entityManager12 = .EntityManager

		                    Unity.Entities.Entity localUser = .GetLocalUser()

		                    ProjectM.ProgressionUtility.GetMappedShapeshiftAbilities(local4, entityManager12, localUser, existingSystem3) //(NativeList`1& output, EntityManager entityManager, Entity userEntity, GameDataSystem gameDataSystem)

		                    System.Boolean isInputUp7 = .IsInputUp(0x400000000000000) //(InputFlag flag)

		                    if (isInputUp7 == False)
                                goto INSN_182557F7B
                            endif
		                    ulong local166 = 0

		                    ProjectM.PrefabGUID item = .Item
		                    System.Int32 local168 = item.GuidHash
		                    ulong local169 = 0

		                    [instruction error - managed method being called is null]
		                    System.Int32 local171 = item.GuidHash

		                    [instruction error - managed method being called is null]

		                    if (item == 0)
                                goto INSN_182557F7B
                            endif

		                    INSN_18255799B:
		                    ulong local173 = 0

		                    local168.Add(local173) //(T item)

		                    INSN_182557A22:

		                    Unity.Entities.World world5 = .World

		                    ProjectM.GameDataSystem existingSystem4 = world5.GetExistingSystem<ProjectM.GameDataSystem>()

		                    world5.Clear()

		                    Unity.Entities.World world6 = .World

		                    ProjectM.PrefabCollectionSystem existingSystem5 = world6.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		                    System.Boolean boolean20 = .HasSingleton<ProjectM.Network.LocalUser>()

		                    if (boolean20 == False)
                                goto INSN_182557E78
                            endif

		                    Unity.Entities.Entity singletonEntity3 = .GetSingletonEntity()

		                    Unity.Entities.EntityManager entityManager13 = .EntityManager

		                    System.Boolean boolean21 = .HasComponent<ProjectM.EmoteAbility>(singletonEntity3) //(Entity entity)

		                    if (boolean21 == False)
                                goto INSN_182557E78
                            endif

		                    Unity.Entities.EntityManager entityManager14 = .EntityManager

		                    System.Boolean boolean22 = .HasComponent<ProjectM.Controller>(singletonEntity3) //(Entity entity)

		                    if (boolean22 == False)
                                goto INSN_182557E78
                            endif

		                    Unity.Entities.EntityManager entityManager15 = .EntityManager

		                    System.Boolean boolean23 = .HasComponent<ProjectM.Network.User>(singletonEntity3) //(Entity entity)

		                    if (boolean23 == False)
                                goto INSN_182557E78
                            endif

		                    Unity.Entities.EntityManager entityManager16 = .EntityManager

		                    ProjectM.Controller componentData4 = .GetComponentData<ProjectM.Controller>()
		                    System.Int32 version2 = componentData4.PreviouslyControlled.Version

		                    System.Boolean boolean24 = .TryGetSyncedEntity(local3) //(Entity& entity)

		                    if (boolean24 == False)
                                goto INSN_182557C29
                            endif

		                    Unity.Entities.EntityManager entityManager17 = .EntityManager

		                    System.Boolean boolean25 = .HasComponent<ProjectM.Mounter>(local3) //(Entity entity)

		                    if (boolean25 == False)
                                goto INSN_182557C29
                            endif

		                    Unity.Entities.EntityManager entityManager18 = .EntityManager

		                    ProjectM.Mounter componentData5 = .GetComponentData<ProjectM.Mounter>()
		                    ulong local206 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    INSN_182557C29:

		                    ..ctor(2) //(Allocator allocator)

		                    Unity.Entities.EntityManager entityManager19 = .EntityManager

		                    ProjectM.ProgressionUtility.GetMappedEmoteAbilities(local4, entityManager19, singletonEntity3, existingSystem4) //(NativeList`1& output, EntityManager entityManager, Entity userEntity, GameDataSystem gameDataSystem)

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean26 = .MoveNext()

		                    if (boolean26 == False)
                                goto INSN_182557E06
                            endif

		                    ProjectM.PrefabGUID current2 = .Current
		                    System.Int32 local216 = current2.GuidHash

		                    ProjectM.ManagedDataRegistry managedDataRegistry2 = existingSystem4.ManagedDataRegistry

		                    System.Boolean boolean27 = .TryGet<ProjectM.ManagedAbilityGroupData>()

		                    if (boolean27 == False)
                                goto INSN_182557CC0
                            endif
		                    ulong local220 = 0
		                      = local3.
		                      = local3.

		                    .Add(local3) //(T item)

		                    INSN_182557E06:
		                    local138 += 1
		                    ulong local225 = 0

		                    .Dispose()

		                    if (local3 != 0)
                                goto INSN_1825584CB
                            endif

		                    if (local138 == 0)
                                goto INSN_182557E9E
                            endif
		                    System.Int32 local226 = local138 - 1

		                    if ( != 0x7E9)
                                goto INSN_182557E9E
                            endif

		                    INSN_182557E78:
		                      = local226.

		                    if ( >= local226)
                                goto INSN_182557F20
                            endif

		                    INSN_182557E9E:
		                    ulong local227 = 0

		                    INSN_182557F20:

		                    if ( == 0)
                                goto INSN_182557F48
                            endif

		                    local226.Clear()
		                    System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData> _EmoteWheelDataList = this._EmoteWheelDataList

		                    INSN_182557F48:

		                    if ( <= 0)
                                goto INSN_18255789F
                            endif

		                    this.GenerateWheel(_EmoteWheelDataList) //(List`1 actionList)

		                    INSN_182557F7B:

		                    System.Boolean isInputUp8 = .IsInputUp(0x800000000000000) //(InputFlag flag)

		                    if (isInputUp8 == False)
                                goto INSN_182558251
                            endif

		                    ProjectM.PrefabGUID item2 = .Item
		                    System.Int32 local233 = item2.GuidHash
		                    ulong local234 = 0

		                    [instruction error - managed method being called is null]
		                    System.Int32 local236 = item2.GuidHash

		                    [instruction error - managed method being called is null]

		                    if (item2 == 0)
                                goto INSN_182558251
                            endif

		                    ProjectM.PrefabGUID item3 = .Item
		                    System.Int32 local239 = item3.GuidHash

		                    .DoAction()

		                    INSN_182557FF6:

		                    System.Boolean boolean28 = UnityEngine.Object.op_Inequality()

		                    if (boolean28 == False)
                                goto INSN_182558313
                            endif

		                    if ( <= 0)
                                goto INSN_182558313
                            endif

		                    System.Boolean isInputPressed2 = .IsInputPressed(0x40000000000000) //(InputFlag flag)

		                    if (isInputPressed2 == False)
                                goto INSN_182558313
                            endif
		                      = isInputPressed2.

		                    System.Boolean activeSelf3 = .activeSelf

		                    if (activeSelf3 != False)
                                goto INSN_1825580D6
                            endif

		                    UnityEngine.RectTransform rect = .Rect

		                    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		                    System.Single single = mousePosition.z

		                    rect.set_position()

		                    INSN_1825580D6:
		                      = rect.

		                    StunShared.UI.UIHelper.SetActive()
		                    ulong local255 = 0

		                    rect.UpdateWheel(local255) //(Boolean isGamepad)
		                      = mousePosition.

		                    System.Boolean activeSelf4 = rect.activeSelf

		                    if (activeSelf4 != False)
                                goto INSN_18255836A
                            endif
		                    ulong local259 = 0

		                    System.Boolean boolean29 = UnityEngine.Object.op_Inequality(rect, local259) //(Object x, Object y)

		                    if (boolean29 == False)
                                goto INSN_18255836A
                            endif

		                    if ( <= 0)
                                goto INSN_18255836A
                            endif

		                    System.Boolean isInputPressed3 = .IsInputPressed(0x4000000) //(InputFlag flag)

		                    if (isInputPressed3 == False)
                                goto INSN_18255836A
                            endif
		                      = isInputPressed3.

		                    System.Boolean activeSelf5 = .activeSelf

		                    if (activeSelf5 != False)
                                goto INSN_18255820C
                            endif

		                    UnityEngine.RectTransform rect2 = .Rect

		                    UnityEngine.Vector3 mousePosition2 = UnityEngine.Input.mousePosition
		                    System.Single single2 = mousePosition2.z

		                    rect2.set_position()

		                    INSN_18255820C:
		                      = rect2.

		                    StunShared.UI.UIHelper.SetActive()
		                    ulong local273 = 0

		                    rect2.UpdateWheel(local273) //(Boolean isGamepad)
		                endif
                        
		                return

		                INSN_182558251:

		                System.Boolean isInputUp9 = inputState.IsInputUp(0x1000000000000000) //(InputFlag flag)

		                if (isInputUp9 == False)
                            goto INSN_1825582BC
                        endif

		                ProjectM.PrefabGUID item4 = .Item
		                System.Int32 local277 = item4.GuidHash
		                ulong local278 = 0

		                [instruction error - managed method being called is null]
		                System.Int32 local280 = item4.GuidHash

		                [instruction error - managed method being called is null]

		                if (item4 == 0)
                            goto INSN_1825582BC
                        endif

		                ProjectM.PrefabGUID item5 = .Item

		                INSN_1825582BC:

		                System.Boolean isInputUp10 = inputState.IsInputUp(0x2000000000000000) //(InputFlag flag)

		                if (isInputUp10 == False)
                            goto INSN_182557FF6
                        endif

		                ProjectM.PrefabGUID item6 = .Item
		                System.Int32 local285 = item6.GuidHash
		                ulong local286 = 0

		                [instruction error - managed method being called is null]
		                System.Int32 local288 = item6.GuidHash

		                [instruction error - managed method being called is null]

		                if (item6 == 0)
                            goto INSN_182557FF6
                        endif

		                INSN_182558313:
		                ProjectM.UI.ActionWheel _ActionWheel9 = this._ActionWheel
		                ulong local291 = 0

		                System.Boolean boolean30 = UnityEngine.Object.op_Inequality(_ActionWheel9, local291) //(Object x, Object y)

		                if (boolean30 == False)
                            goto INSN_182558108
                        endif
		                ProjectM.UI.ActionWheel _ActionWheel10 = this._ActionWheel
		                ulong local295 = 0
		                UnityEngine.GameObject parent2 = _ActionWheel10.Parent

		                StunShared.UI.UIHelper.SetActive(parent2, local295) //(GameObject gameObject, Boolean isActive)

		                INSN_18255836A:
		                ProjectM.UI.ActionWheel _EmoteWheel2 = this._EmoteWheel
		                ulong local299 = 0

		                System.Boolean boolean31 = UnityEngine.Object.op_Inequality(_EmoteWheel2, local299) //(Object x, Object y)

		                if (boolean31 == False)
                            goto INSN_18255823E
                        endif
		                ProjectM.UI.ActionWheel _EmoteWheel3 = this._EmoteWheel

		                INSN_1825583B0:
		                ProjectM.UI.ActionWheel _EmoteWheel4 = this._EmoteWheel
		                ulong local304 = 0
		                UnityEngine.GameObject parent3 = _EmoteWheel4.Parent

		                StunShared.UI.UIHelper.SetActive(parent3, local304) //(GameObject gameObject, Boolean isActive)
		                ProjectM.UI.ActionWheel _ActionWheel11 = this._ActionWheel
		                ulong local308 = 0
		                UnityEngine.GameObject parent4 = _ActionWheel11.Parent

		                StunShared.UI.UIHelper.SetActive(parent4, local308) //(GameObject gameObject, Boolean isActive)
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void DoAction(ProjectM.PrefabGUID prefabGUID, ProjectM.UI.ActionWheelData/ActionType actionType, System.Boolean exitOnSameForm)
		System.Int32 local4 = actionType.value__
		System.Int32 local5 = prefabGUID.GuidHash
		ProjectM.UI.ActionWheel _ActionWheel = this._ActionWheel
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ActionWheel, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ActionWheel _ActionWheel2 = this._ActionWheel
		endif
        
		ProjectM.UI.ActionWheel _EmoteWheel = this._EmoteWheel
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_EmoteWheel, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18255682C
        endif
		ProjectM.UI.ActionWheel _EmoteWheel2 = this._EmoteWheel

		INSN_18255682C:

		if (local4 == 0)
            goto INSN_182556874
        endif

		if (local4 == 0)
            goto INSN_182556857
        endif

		if (local4 != 1)
            goto INSN_18255688F
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.EventHelper.TryUseEmote()

		INSN_182556857:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.EventHelper.TryUseDefaultAction()

		INSN_182556874:

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.EventHelper.TryEnterShapeshift()

		INSN_18255688F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void OnDestroy()
		ProjectM.UI.ActionWheel _ActionWheel = this._ActionWheel
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ActionWheel, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ActionWheel _ActionWheel2 = this._ActionWheel

		    UnityEngine.GameObject gameObject = _ActionWheel2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ActionWheel _EmoteWheel = this._EmoteWheel
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_EmoteWheel, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182558CE9
        endif
		ProjectM.UI.ActionWheel _EmoteWheel2 = this._EmoteWheel

		UnityEngine.GameObject gameObject2 = _EmoteWheel2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_182558CE9:
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetLocalUser_LambdaJob0_entityQuery = this.<>GetLocalUser_LambdaJob0_entityQuery
		ulong local11 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetLocalUser_LambdaJob0_profilerMarker = this.<>GetLocalUser_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0>(local7, <>GetLocalUser_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_182556B6E
        endif

		[instruction error - managed method being called is null]
		return local2

		INSN_182556B6E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void <OnUpdate>b__7_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase& canvasBase)
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ActionWheel actionWheel = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ActionWheel>()
		this._ActionWheel = actionWheel
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void <OnUpdate>b__7_1(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase& canvasBase)
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ActionWheel actionWheel = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ActionWheel>()
		this._EmoteWheel = actionWheel
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant31 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant31' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		System.Int64 local17 = 1
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local18[0] = componentType2
		entityQueryDesc2.All = local18

		[instruction error - managed method being called is null]
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant52 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant51

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant52' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.EntityQueryDesc[] local25 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local25[0] = entityQueryDesc3
		System.Int64 local28 = 1
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local29[0] = componentType3
		entityQueryDesc3.All = local29

		[instruction error - managed method being called is null]
		this.<>GetLocalUser_LambdaJob0_entityQuery = constant72
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local38 = 0
		ulong local39 = 0
		System.Int32 constant82 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetLocalUser_LambdaJob0", {'constant82' (constant value of type System.UInt16)}, local38, local39) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetLocalUser_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local41 = 1
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local42[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_42 = constant91
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetLocalUser_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionWheelSystem
	static System.Void Initialize$<>c__DisplayClass_GetLocalUser_LambdaJob0_RunWithoutJobSystem_0000150B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


