Type: LinksHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ulong local4 = 0
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LinksHUD, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.LinksHUDParent _LinksHUD2 = this._LinksHUD
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup = _LinksHUD2.LinkElementSelectionGroup
		      = linkElementSelectionGroup.

		    if (local4 < )
		        ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup2 = _LinksHUD2.LinkElementSelectionGroup

		        System.Boolean boolean2 = linkElementSelectionGroup2.TryGetEntry(local4, local4) //(Int32 index, T& entry)

		        if (boolean2 != False)

		            if ( != 0)
		            endif
                    
		            ProjectM.UI.LinksHUDParent _LinksHUD3 = this._LinksHUD
		            local4 += 1
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local4 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LinksHUD, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.LinksHUDParent _LinksHUD2 = this._LinksHUD
		    ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup = _LinksHUD2.LinkElementSelectionGroup

		    linkElementSelectionGroup.ResetState()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 100) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnDestroy()
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LinksHUD, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.LinksHUDParent _LinksHUD2 = this._LinksHUD

		    UnityEngine.GameObject gameObject = _LinksHUD2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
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
                goto INSN_18106867E
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.PrefabGUID>()

		    if (boolean3 == False)
                goto INSN_181068674
            endif
		    return True
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		localUser.Index = boolean

		INSN_181068674:
		ulong local18 = 0

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_18106867E:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_LinksHUD, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
                goto INSN_18106852C
            endif

		    this.InitializeLinksHUD()
		endif
        
		ulong local13 = 0

		System.Boolean boolean3 = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean3 == False)
            goto INSN_18106851E
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		ulong local17 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Controller componentData = this.GetComponentData<ProjectM.Controller>(local17) //(Entity entity)
		System.Int32 version = componentData.PreviouslyControlled.Version

		System.Boolean boolean4 = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean4 == False)
            goto INSN_18106852C
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean5 = this.HasComponent<ProjectM.PrefabGUID>(local3) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181068525
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean6 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean6 == False)
            goto INSN_18106852C
        endif
		System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas = this._LinksDatas

		while (local3 < )
		    ulong local33 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _LinksDatas._items
		    T t = _items[local3]

		    Unity.Entities.World world = base.World

		    ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(world) //(World clientWorld)

		    if (currentMenu == world)
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas2 = this._LinksDatas

		    _LinksDatas2.set_Item()
		    System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas3 = this._LinksDatas
		    local3 += 1
		    local3 += 48
		endwhile
        
		ulong local43 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean7 = this.HasComponent<ProjectM.UnlockedAbilityElement>(local43) //(Entity entity)

		if (boolean7 == False)
            goto INSN_181068111
        endif
		ulong local46 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer = .GetBuffer<ProjectM.UnlockedAbilityElement>(local46) //(Entity entity)

		System.Int32 length = .Length

		INSN_181068111:
		ulong local50 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean8 = this.HasComponent<ProjectM.UnlockedShapeshiftElement>(local50) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181068189
        endif
		ulong local53 = 0

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedShapeshiftElement> buffer2 = .GetBuffer<ProjectM.UnlockedShapeshiftElement>(local53) //(Entity entity)

		System.Int32 length2 = .Length
		length += length2

		INSN_181068189:
		System.Int32 unlockedSpells = this.UnlockedSpells

		if (unlockedSpells != 0)
            goto INSN_1810681A0
        endif

		if (length == 0)
            goto INSN_18106827A
        endif
		this.UnlockedSpells = length

		INSN_1810681A0:

		if (unlockedSpells == length)
            goto INSN_18106827A
        endif
		System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas4 = this._LinksDatas
		this.UnlockedSpells = length
		System.Int64 local59 = 1

		if (local3 < )
		    ulong local60 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas5 = this._LinksDatas
		    T[] _items2 = _LinksDatas4._items
		    T t2 = _items2[local3]

		    _LinksDatas5.set_Item()
		    System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas6 = this._LinksDatas
		    local3 += 1
		    local3 += 48

		    if (_LinksDatas6 == 0)
		    endwhile
            
		    goto INSN_181068276
            
		else

		    INSN_18106827A:
		    ulong local65 = 0

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetBuffer<ProjectM.UnlockedVBlood>(entityManager8, local65, local1) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean9 != False)

		        System.Int32 length3 = .Length

		        if (length3 > this.PendingVBloods)

		            UnityEngine.Debug.Log("!") //(Object message)
		            System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas7 = this._LinksDatas

		            if (local3 < )
		                ulong local71 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items3 = _LinksDatas7._items
		                T t3 = _items3[local3]

		                if (_items3 == 26)

		                    System.Int32 length4 = .Length
		                    System.Boolean local75 = length4 > 0
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas8 = this._LinksDatas

		                _LinksDatas8.set_Item()
		                System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas9 = this._LinksDatas
		                local3 += 1
		                local3 += 48

		                if (_LinksDatas9 == 0)
		                endwhile
                        
		                goto INSN_1810683BF
                        
		            else
		            endif
                    

		            System.Int32 length5 = .Length
		            this.PendingVBloods = length5
		        endif
                
		        ProjectM.InputSystem _InputSystem = this._InputSystem
		        System.Int32 inputChangeVersion = _InputSystem.InputChangeVersion

		        if (this.LastInputVersion != inputChangeVersion)
		            System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas10 = this._LinksDatas

		            if (local3 < )
		                ulong local83 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items4 = _LinksDatas10._items
		                ProjectM.InputSystem _InputSystem2 = this._InputSystem
		                T t4 = _items4[local3]

		                _InputSystem2.GetKeyInputMap()
		                System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas11 = this._LinksDatas

		                _LinksDatas11.set_Item()
		                System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas12 = this._LinksDatas
		                local3 += 1
		                local3 += 48

		                if (_LinksDatas12 == 0)
		                endwhile
                        
		                goto INSN_1810684DE
                        
		            else
		                ProjectM.InputSystem _InputSystem3 = this._InputSystem
		                System.Int32 inputChangeVersion2 = _InputSystem3.InputChangeVersion
		                this.LastInputVersion = inputChangeVersion2
		            else

		                if (local59 != 0)
		                endif
                        
		                ProjectM.UI.LinksHUDParent _LinksHUD2 = this._LinksHUD
		                ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup = _LinksHUD2.LinkElementSelectionGroup
		                ulong local94 = 0
		                System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas13 = this._LinksDatas

		                linkElementSelectionGroup.Refresh(_LinksDatas13, local94) //(List`1 entries, Boolean selectOnMouseDown)

		                INSN_18106851E:
		                ulong local96 = 0

		                [instruction error - managed method being called is null]

		                INSN_181068525:
		                ulong local97 = 0

		                [instruction error - managed method being called is null]
		            endif
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void InitializeLinksHUD()
		ulong local1 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI
		  = uIComponents.
		  = uIComponents.

		ProjectM.UI.LinksHUDParent linksHUDParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.LinksHUDParent>()
		this._LinksHUD = linksHUDParent
		System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data>()

		list..ctor()
		this._LinksDatas = list
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ulong local7 = 0
		ProjectM.UI.LinksHUDDataArray menuData = _LinksHUD.MenuData

		System.Int32 count = menuData.Count
		ProjectM.UI.LinksHUDParent _LinksHUD2 = this._LinksHUD

		if (local7 < count)
		    ProjectM.UI.LinksHUDDataArray menuData2 = _LinksHUD2.MenuData

		    ProjectM.UI.LinksHUDData item = menuData2.Item
		    StunLocalization.LocalizationKey name = item.Name
		    UnityEngine.Sprite icon = item.Icon
		    System.Int64 keybind = item.Keybind
		    ProjectM.UI.HUDMenuType hUDMenuType = item.HUDMenuType
		    System.Collections.Generic.List`1<ProjectM.UI.LinksHUDElement/Data> _LinksDatas = this._LinksDatas

		    _LinksDatas.Add()
		    ProjectM.UI.LinksHUDParent _LinksHUD3 = this._LinksHUD
		    local7 += 1
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup = _LinksHUD2.LinkElementSelectionGroup
		System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		action..ctor(this, {'<InitializeLinksHUD>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		action. = action
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void <InitializeLinksHUD>b__15_0(System.Int32 itemIndex)
		ulong local2 = 0
		ProjectM.UI.LinksHUDParent _LinksHUD = this._LinksHUD
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.LinksHUDElement,ProjectM.UI.LinksHUDElement/Data> linkElementSelectionGroup = _LinksHUD.LinkElementSelectionGroup

		System.Boolean boolean = linkElementSelectionGroup.TryGetEntry(itemIndex, local2) //(Int32 index, T& entry)

		if (boolean != False)
		      = local2.

		    if (linkElementSelectionGroup == 4)
                goto INSN_181068797
            endif

		    if (linkElementSelectionGroup == 14)
                goto INSN_181068782
            endif
		      = local2.

		    UnityEngine.GameObject gameObject = linkElementSelectionGroup.gameObject
		    ulong local9 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)
		    ulong local10 = 0

		    Unity.Entities.World world = base.World
		      = local2.

		    ProjectM.UI.HUDMenuManager.ToggleMenu(world, local10) //(World clientWorld, HUDMenuType menu)
		endif
        
		return

		INSN_181068782:
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		return

		INSN_181068797:

		..ctor()

		Unity.Entities.World world2 = .World

		ProjectM.UI.HUDMenuManager.ToggleMenu<ProjectM.UI.CharacterMenu/InitData>(world2, 1, local2) //(World clientWorld, HUDMenuType menu, Nullable`1 initData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_29 = constant12
		return
		throw new System.NullReferenceException()


