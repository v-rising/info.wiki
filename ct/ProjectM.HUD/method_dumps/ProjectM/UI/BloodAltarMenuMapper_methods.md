Type: BloodAltarMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		System.Int32 local4 = controllerType.value__
		keyFlags.value__ = constant4
		ProjectM.UI.BloodAltarSubMenu local5 = this._BloodAltarSubMenu
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = UnityEngine.Object.op_Inequality(local5, local7) //(Object x, Object y)

		if (local8 != False)
		    ProjectM.UI.BloodAltarSubMenu local9 = this._BloodAltarSubMenu
		    ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> local10 = local9.HuntGridSelectionGroup

		    if (local10 != 0)

		        if ( < 0)
		        endif
                
		        ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local11 = local9.UnlockPowersSelectionGroup

		        if (local11 != 0)

		            if ( < 0)
		            endif
                    
		            ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local12 = local9.UnlockBlueprintsSelectionGroup

		            if (local12 != 0)

		                if ( < 0)
		                endif
                        
		                ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> local13 = local9.UnlockRecipesSelectionGroup

		                if (local13 == 0)
                            goto INSN_181CB1FA8
                        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		System.Int32 1 = 1

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(1) //(InputFlag flag)

		if (isInputUpInThisContext != False)

		    Unity.Entities.World world = base.World

		    ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)
		endif
        
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_BloodAltarSubMenu, local9) //(Object x, Object y)

		if (boolean == False)
            goto INSN_181CB251D
        endif
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu2 = this._BloodAltarSubMenu
		ProjectM.UI.SimpleStunButton button = _BloodAltarSubMenu2.Button

		if ( == 0)
            goto INSN_181CB251D
        endif

		UnityEngine.GameObject gameObject = button.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy == False)
            goto INSN_181CB251D
        endif

		System.Boolean isInputDown = inputState.IsInputDown(0x20000000000000) //(InputFlag flag)

		if (isInputDown == False)
            goto INSN_181CB251D
        endif
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu3 = this._BloodAltarSubMenu
		BloodAltarHuntEntry _SelectedHunt = _BloodAltarSubMenu3._SelectedHunt
		BloodAltarHuntEntry _SelectedHunt2 = _BloodAltarSubMenu3._SelectedHunt
		ulong local24 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_SelectedHunt2, local24) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181CB251D
        endif

		if ( != 0)
            goto INSN_181CB252D
        endif

		if ( != 0)
            goto INSN_181CB252D
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.EventHelper.TryTrackVBloodUnit()

		INSN_181CB251D:
		return

		INSN_181CB252D:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.EventHelper.TryStopTrackVBloodUnit(entityManager2) //(EntityManager entityManager)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BloodAltarMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant21
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local9[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant30

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnDestroy()
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_BloodAltarSubMenu, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu2 = this._BloodAltarSubMenu

		    UnityEngine.GameObject gameObject = _BloodAltarSubMenu2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void Button_OnClick()
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		BloodAltarHuntEntry _SelectedHunt = _BloodAltarSubMenu._SelectedHunt
		BloodAltarHuntEntry _SelectedHunt2 = _BloodAltarSubMenu._SelectedHunt
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedHunt2, local6) //(Object x, Object y)

		if (boolean != False)

		    if ( != 0)
                goto INSN_181CB1E5B
            endif

		    if ( != 0)
                goto INSN_181CB1E5B
            endif

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.EventHelper.TryTrackVBloodUnit()
		endif
        
		return

		INSN_181CB1E5B:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.EventHelper.TryStopTrackVBloodUnit(entityManager2) //(EntityManager entityManager)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local6 = 521

		_InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.BloodAltarMenu/InitData>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnStartRunning>b__13_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.BloodAltarMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopInteractingWithObjectEvent>()
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Audio.StationSounds.PlayCloseSound(entityManager3, _Target) //(EntityManager entityManager, Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.BloodAltarMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Boolean ShowTooltip(ResearchEntry hoveredUnlock)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = orCreateSystem2._PrefabGuidToEntityMap

		ProjectM.ManagedDataRegistry managedDataRegistry = orCreateSystem.ManagedDataRegistry
		ProjectM.PrefabGUID entryId = hoveredUnlock.EntryId

		System.Boolean boolean = .TryGet<ProjectM.ManagedTechData>(entryId, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean != False)

		    if ( != local3)

		        Unity.Entities.Entity item = .Item

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.ProgressionBookShapeshiftElement>(entityManager, item, local2) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		        if (boolean2 != False)

		            System.Int32 length = .Length

		            if (length > 0)

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()

		                    if (isNullOrEmpty == False)

		                        System.String string = System.String.Concat("", "
                                ") //(String str0, String str1)
		                    endif
                            

		                    ProjectM.ProgressionBookShapeshiftElement item2 = .Item
		                    ProjectM.PrefabGUID local28 = item2.Shapeshift

		                    Unity.Entities.Entity item3 = .Item

		                    Unity.Entities.EntityManager entityManager2 = .EntityManager

		                    ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager2, item3) //(EntityManager manager, Entity entity)
		                    StunLocalization.LocalizationKey name = componentData.Name
		                    System.Int64 local35 = 1

		                    System.String string2 = StunLocalization.Localization.Get(name, local35) //(LocalizationKey key, Boolean logIfNotExists)

		                    System.String string3 = System.String.Concat("", string2) //(String str0, String str1)
		                    local3 += 1

		                    System.Int32 length3 = .Length
		                endif
                        

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.TechUnlockAbilityBuffer>(entityManager3, item, local2) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		                if (boolean3 == False)
                            goto INSN_181CB32A1
                        endif

		                System.Int32 length4 = .Length

		                if (length4 <= 0)
                            goto INSN_181CB32A1
                        endif

		                System.Int32 length5 = .Length

		                if (length5 <= 0)
                            goto INSN_181CB32A1
                        endif

		                System.Boolean isNullOrEmpty2 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()

		                if (isNullOrEmpty2 != False)
                            goto INSN_181CB31E8
                        endif

		                System.String string4 = System.String.Concat("", "
                        ") //(String str0, String str1)

		                INSN_181CB31E8:

		                ProjectM.TechUnlockAbilityBuffer item4 = .Item
		                ProjectM.PrefabGUID local50 = item4.Guid

		                Unity.Entities.Entity item5 = .Item

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                ProjectM.AbilityTooltipData componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager4, item5) //(EntityManager manager, Entity entity)
		                StunLocalization.LocalizationKey name2 = componentData2.Name
		                System.Int64 local57 = 1

		                System.String string5 = StunLocalization.Localization.Get(name2, local57) //(LocalizationKey key, Boolean logIfNotExists)

		                System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)
		                local3 += 1

		                System.Int32 length6 = .Length

		                INSN_181CB32A1:

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.TechUnlockRecipeBuffer>(entityManager5, item, local2) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		                if (boolean4 == False)
                            goto INSN_181CB358E
                        endif

		                System.Int32 length7 = .Length

		                if (length7 <= 0)
                            goto INSN_181CB358E
                        endif
		                ulong local66 = 0

		                System.Int32 length8 = .Length

		                if (local66 >= length8)
                            goto INSN_181CB358E
                        endif
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = orCreateSystem.<RecipeHashLookupMap>k__BackingField

		                ProjectM.TechUnlockRecipeBuffer item6 = .Item
		                ProjectM.PrefabGUID local70 = item6.Guid

		                TValue item7 = .Item

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean5 = .MoveNext()

		                if (boolean5 == False)
                            goto INSN_181CB34D6
                        endif

		                ProjectM.RecipeOutputBuffer current = .Current

		                ProjectM.ManagedDataRegistry managedDataRegistry2 = orCreateSystem.ManagedDataRegistry
		                ulong local83 = 0
		                ProjectM.PrefabGUID local84 = current.Guid

		                ProjectM.ManagedItemData orDefault = .GetOrDefault<ProjectM.ManagedItemData>(local84, local83) //(PrefabGUID prefabGUID, T defaultValue)

		                System.Boolean isNullOrEmpty3 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(string6) //(IEnumerable`1 source)

		                if (isNullOrEmpty3 != False)
                            goto INSN_181CB3491
                        endif

		                System.String string7 = System.String.Concat(string6, "
                        ") //(String str0, String str1)

		                INSN_181CB3491:
		                StunLocalization.LocalizationKey name3 = orDefault.Name
		                System.Int64 local91 = 1

		                System.String string8 = StunLocalization.Localization.Get(name3, local91) //(LocalizationKey key, Boolean logIfNotExists)

		                System.String string9 = System.String.Concat(string7, string8) //(String str0, String str1)

		                INSN_181CB34D6:
		                local3 += 1

		                .Dispose()

		                if (local3 != 0)
                            goto INSN_181CB3C65
                        endif

		                if (local3 == 0)
                            goto INSN_181CB357E
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_181CB357E:
		                local66 += 1

		                INSN_181CB358E:

		                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                System.Boolean boolean6 = EntityManagerExtensions.TryGetBuffer<ProjectM.TechUnlockBlueprintBuffer>(entityManager7, item, local2) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		                if (boolean6 == False)
                            goto INSN_181CB36DD
                        endif

		                System.Int32 length9 = .Length

		                if (length9 <= 0)
                            goto INSN_181CB36DD
                        endif
		                ulong local101 = 0

		                System.Int32 length10 = .Length

		                if (length10 <= 0)
                            goto INSN_181CB36D5
                        endif

		                System.Boolean isNullOrEmpty4 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(string9) //(IEnumerable`1 source)

		                if (isNullOrEmpty4 != False)
                            goto INSN_181CB3628
                        endif

		                System.String string10 = System.String.Concat(string9, "
                        ") //(String str0, String str1)

		                INSN_181CB3628:

		                ProjectM.ManagedDataRegistry managedDataRegistry3 = orCreateSystem.ManagedDataRegistry

		                ProjectM.TechUnlockBlueprintBuffer item8 = .Item
		                ProjectM.PrefabGUID local109 = item8.Guid

		                System.Boolean boolean7 = .TryGet<ProjectM.ManagedBlueprintData>(local109, local3) //(PrefabGUID prefabGUID, T& component)
		                  = local3.
		                System.Int64 local112 = 1

		                System.String string11 = StunLocalization.Localization.Get(name3, local112) //(LocalizationKey key, Boolean logIfNotExists)

		                System.String string12 = System.String.Concat(string10, string11) //(String str0, String str1)
		                local101 += 1

		                System.Int32 length11 = .Length

		                INSN_181CB36D5:

		                INSN_181CB36DD:
		                  = length11.

		                UnityEngine.RectTransform rect = .Rect
		                System.Int32 1 = 1

		                UnityEngine.Vector3 anchoredPosition = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		                System.Single single = anchoredPosition.z

		                UnityEngine.Vector3 up = UnityEngine.Vector3.up
		                System.Single single2 = up.z
		                ulong local125 = 0

		                System.Int32 height = UnityEngine.Screen.height
		                 += height
		                System.UInt64 local128 = (System.UInt64) height / 45
		                local128 += local128
		                ulong local129 = 0

		                ..ctor(localPlayer) //(T value)
		                ulong local130 = 0
		                ulong local131 = 0
		                ulong local132 = 0

		                System.Boolean boolean8 = item.SetTooltip()
		                return boolean8
		            endif
                    
		            ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		            ProjectM.UI.FakeTooltip fakeTooltip = _BloodAltarSubMenu.FakeTooltip

		            UnityEngine.RectTransform rect2 = hoveredUnlock.Rect
		            System.Int32 1 = 1

		            UnityEngine.Vector3 anchoredPosition2 = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		            System.Single single3 = anchoredPosition2.z

		            UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		            System.Single single4 = up2.z
		            ulong local150 = 0

		            System.Int32 height2 = UnityEngine.Screen.height
		             += height2
		            System.UInt64 local153 = (System.UInt64) height2 / 45
		            local153 += local153
		            ProjectM.PrefabGUID entryId2 = hoveredUnlock.EntryId
		            ulong local155 = 0

		            ..ctor(localPlayer) //(T value)
		            ulong local156 = 0
		            ulong local157 = 0
		            ulong local158 = 0
		            System.Int32 local165 = entryId2.GuidHash
		            throw new System.NullReferenceException()

		            INSN_181CB3C65:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ProjectM.UI.BloodAltarMenuMapper/<>c__DisplayClass17_0 enumeratorInstance = new ProjectM.UI.BloodAltarMenuMapper/<>c__DisplayClass17_0()

		enumeratorInstance..ctor()
		ulong local5 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.returnEntity = enumeratorInstance

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithAll<ProjectM.Network.LocalUser>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		Unity.Entities.EntityQueryBuilder/F_E f_E = new Unity.Entities.EntityQueryBuilder/F_E()

		f_E..ctor(enumeratorInstance, {'<GetLocalUser>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach(f_E) //(F_E action)
		Unity.Entities.Entity returnEntity = enumeratorInstance.returnEntity
		return returnEntity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_181CB211C
            endif

		    if (local12 == 0)
                goto INSN_181CB210A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_181CB210A
            endif
		    return local2

		    INSN_181CB210A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_181CB211C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void .ctor()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0
		this._Target = List`1

		[instruction error - managed method being called is null]
		this._InteractBuff = List`1
		System.Collections.Generic.List`1<InputContextEntry/Data> list = new System.Collections.Generic.List`1<InputContextEntry/Data>()

		list..ctor()
		this._BloodAltarContextEntriesCache = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void <OnStartRunning>b__13_0(Unity.Entities.Entity entity, ProjectM.UI.BloodAltarMenu/InitData& initData)
		this._Target = constant1
		Unity.Entities.Entity interactBuff = initData.InteractBuff
		this._InteractBuff = interactBuff

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Audio.StationSounds.PlayOpenSound(entityManager, _Target) //(EntityManager entityManager, Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void <OnStartRunning>b__13_1(Unity.Entities.Entity entity, ProjectM.UI.BloodAltarMenu bloodAltarMenu)
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_BloodAltarSubMenu, local12) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform subMenusParent = bloodAltarMenu.SubMenusParent
		    ProjectM.UI.BloodAltarSubMenu bloodAltarSubMenu = bloodAltarMenu.BloodAltarSubMenu

		    ProjectM.UI.BloodAltarSubMenu bloodAltarSubMenu2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.BloodAltarSubMenu>(bloodAltarSubMenu, subMenusParent) //(T prefab, RectTransform anchor)
		    this._BloodAltarSubMenu = bloodAltarSubMenu2
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu2 = this._BloodAltarSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip = _BloodAltarSubMenu2.FakeTooltip

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    fakeTooltip.InitializeTooltip()
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu3 = this._BloodAltarSubMenu
		    ProjectM.UI.FakeTooltip fakeTooltip2 = _BloodAltarSubMenu3.FakeTooltip
		    System.Int32 6 = 6

		    fakeTooltip2.SetPivot(6) //(PivotPresets pivotPresets)
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu4 = this._BloodAltarSubMenu
		    ProjectM.UI.SimpleStunButton button = _BloodAltarSubMenu4.Button
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu5 = this._BloodAltarSubMenu
		    ProjectM.UI.SimpleStunButton button2 = _BloodAltarSubMenu5.Button
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = button2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'Button_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu6 = this._BloodAltarSubMenu
		    ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> huntGridSelectionGroup = _BloodAltarSubMenu6.HuntGridSelectionGroup
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor(this, {'<OnStartRunning>b__13_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    action. = action
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu7 = this._BloodAltarSubMenu
		    ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> huntGridSelectionGroup2 = _BloodAltarSubMenu7.HuntGridSelectionGroup

		    huntGridSelectionGroup2.ResetState()
		    ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu8 = this._BloodAltarSubMenu
		    ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> huntGridSelectionGroup3 = _BloodAltarSubMenu8.HuntGridSelectionGroup
		    ulong local44 = 0

		    huntGridSelectionGroup3.SetFocused(True, local44) //(Boolean focus, Direction direction)
		endif
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		this._BloodAltarSubMenuEntity = entity

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu9 = this._BloodAltarSubMenu
		Unity.Entities.Entity _BloodAltarSubMenuEntity = this._BloodAltarSubMenuEntity

		.AddComponentObject(_BloodAltarSubMenuEntity, _BloodAltarSubMenu9) //(Entity entity, Object componentData)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.BloodAltarSubMenuMapper/BloodAltarTarget>()

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		Unity.Entities.Entity _BloodAltarSubMenuEntity2 = this._BloodAltarSubMenuEntity

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(buffer) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void <OnStartRunning>b__13_2(System.Int32 itemIndex)

		if (constant1 == 0)
		endif
        
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> huntGridSelectionGroup = _BloodAltarSubMenu.HuntGridSelectionGroup

		System.Boolean boolean = huntGridSelectionGroup.TryGetEntry()

		if (boolean == False)
            goto INSN_181CB41DD
        endif
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu2 = this._BloodAltarSubMenu
		_BloodAltarSubMenu2._SelectedHunt = local3

		INSN_181CB41DD:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void <OnUpdate>b__15_0(Unity.Entities.Entity entity, ProjectM.UI.BloodAltarMenu menu)
		ulong local3 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		System.Collections.Generic.List`1<InputContextEntry/Data> _BloodAltarContextEntriesCache = this._BloodAltarContextEntriesCache

		_BloodAltarContextEntriesCache.Clear()
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu = this._BloodAltarSubMenu
		ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> huntGridSelectionGroup = _BloodAltarSubMenu.HuntGridSelectionGroup

		System.Boolean boolean = huntGridSelectionGroup.TryGetHoveredEntry()

		if (boolean != False)
		    ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys
		    System.Int32 2 = 2

		    ProjectM.UI.InputContextsCollection.AddActionToCache()
		endif
        
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu2 = this._BloodAltarSubMenu
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> unlockBlueprintsSelectionGroup = _BloodAltarSubMenu2.UnlockBlueprintsSelectionGroup

		System.Boolean boolean2 = unlockBlueprintsSelectionGroup.TryGetHoveredEntry()

		if (boolean2 == False)
            goto INSN_181CB4352
        endif

		System.Boolean boolean3 = this.ShowTooltip()

		INSN_181CB4352:
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu3 = this._BloodAltarSubMenu
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> unlockRecipesSelectionGroup = _BloodAltarSubMenu3.UnlockRecipesSelectionGroup

		System.Boolean boolean4 = unlockRecipesSelectionGroup.TryGetHoveredEntry()

		if (boolean4 == False)
            goto INSN_181CB4396
        endif

		System.Boolean boolean5 = this.ShowTooltip()
		boolean3 = boolean5

		INSN_181CB4396:
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu4 = this._BloodAltarSubMenu
		ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data> unlockPowersSelectionGroup = _BloodAltarSubMenu4.UnlockPowersSelectionGroup

		System.Boolean boolean6 = unlockPowersSelectionGroup.TryGetHoveredEntry()

		if (boolean6 == False)
            goto INSN_181CB43DA
        endif

		System.Boolean boolean7 = this.ShowTooltip()
		boolean3 = boolean7

		INSN_181CB43DA:
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu5 = this._BloodAltarSubMenu
		ProjectM.UI.SimpleStunButton button = _BloodAltarSubMenu5.Button

		if ( == local3)
            goto INSN_181CB44CF
        endif
		BloodAltarHuntEntry _SelectedHunt = _BloodAltarSubMenu5._SelectedHunt
		ulong local35 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(_SelectedHunt, local35) //(Object x, Object y)

		if (boolean8 == False)
            goto INSN_181CB44CF
        endif
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu6 = this._BloodAltarSubMenu
		LocalizedText buttonText = _BloodAltarSubMenu6.ButtonText

		ProjectM.UI.InputContextsCollection.AddActionToCache()

		INSN_181CB44CF:

		if (boolean3 != False)
            goto INSN_181CB44ED
        endif
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu7 = this._BloodAltarSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip = _BloodAltarSubMenu7.FakeTooltip

		fakeTooltip.DisableTooltip()

		INSN_181CB44ED:
		ProjectM.UI.BloodAltarSubMenu _BloodAltarSubMenu8 = this._BloodAltarSubMenu
		ProjectM.UI.InputContextsCollection controllerInputContexts = _BloodAltarSubMenu8.ControllerInputContexts
		StunShared.UI.EntryGroup`2<InputContextEntry,InputContextEntry/Data> entryGroup = controllerInputContexts.EntryGroup
		System.Collections.Generic.List`1<InputContextEntry/Data> _BloodAltarContextEntriesCache2 = this._BloodAltarContextEntriesCache

		entryGroup.RefreshEntries(_BloodAltarContextEntriesCache2) //(List`1 entryData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


