Type: ClanMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ClanMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant25

		base.RequireForUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameBalanceSettings = constant30
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 501) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(ClanMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local15 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant30 == 0)
		      = local15.

		    ProjectM.UI.ClanMenu_LeaveClanPopup clanMenu_LeaveClanPopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ClanMenu_LeaveClanPopup>(local8, local15) //(T prefab, RectTransform anchor)
		    ulong local17 = 0

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ClanMenu_LeaveClanPopup>(local8, local17) //(T behaviour, Boolean isActive)
		      = clanMenu_LeaveClanPopup.
		      = clanMenu_LeaveClanPopup.
		      = local17.

		    ProjectM.UI.ClanMenu_InvitePlayerPopup clanMenu_InvitePlayerPopup = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ClanMenu_InvitePlayerPopup>(local8, local17) //(T prefab, RectTransform anchor)
		    ulong local19 = 0

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.ClanMenu_InvitePlayerPopup>(local8, local19) //(T behaviour, Boolean isActive)
		      = clanMenu_InvitePlayerPopup.
		      = clanMenu_InvitePlayerPopup.

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    System.String format = localizedKeyValue.IntValue.Format
		    System.String format2 = localizedKeyValue.FloatValue.Format
		    System.Type _ValueType = localizedKeyValue._ValueType

		    .SetKeyValue()
		      = localizedKeyValue.
		      = localizedKeyValue.

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    System.String format3 = localizedKeyValue2.IntValue.Format
		    System.String format4 = localizedKeyValue2.FloatValue.Format
		    System.Type _ValueType2 = localizedKeyValue2._ValueType

		    .SetKeyValue()

		    UnityEngine.GameObject gameObject = .gameObject
		    ulong local37 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local37) //(GameObject gameObject, Boolean isActive)
		      = gameObject.

		    UnityEngine.GameObject gameObject2 = gameObject.gameObject
		    ulong local41 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local41) //(GameObject gameObject, Boolean isActive)
		      = gameObject2.
		      = gameObject2.
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor()

		    .AddListener(unityAction) //(UnityAction call)
		      = unityAction.
		      = unityAction.
		    UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction2..ctor()

		    .AddListener(unityAction2) //(UnityAction`1 call)
		      = unityAction2.
		      = unityAction2.
		    UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		    unityAction3..ctor()

		    .AddListener(unityAction3) //(UnityAction call)
		      = unityAction3.
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor()
		    unityAction3.method_info = action
		      = unityAction3.
		    System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		    action2..ctor()
		    unityAction3.data = action2
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void HandleMemberEntryClicked(System.Int32 itemIndex)
		ulong local3 = 0
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass12_0 enumeratorInstance = new ProjectM.UI.ClanMenuMapper/<>c__DisplayClass12_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.UI.ClanMenu _Menu = this._Menu
		ProjectM.UI.ClanMenu_MemberContextMenu entryParent = _Menu.MemberContextMenu.EntryParent

		UnityEngine.Transform transform = entryParent.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (local3 < local12)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_18299EDD1
        endif

		if (local3 >= local14)
            goto INSN_18299ECC7
        endif
		local3 += local3
		local3 += 1

		INSN_18299ECC7:
		  = local3.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_18299ED51
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local3 += 312
		local3 += constant27
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		local3 += 328
		local3 += constant27

		INSN_18299ED51:
		ulong local17 = 0

		if (local3 == 0)
            goto INSN_18299F152
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_18299ED86
        endif

		INSN_18299ED86:
		ulong local19 = 0

		if (local3 == 0)
            goto INSN_18299F14A
        endif

		UnityEngine.GameObject gameObject = local3.gameObject

		UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endwhile
    
		goto INSN_18299F15F
    
		ulong local24 = 0

		if (local3 == 0)
        goto INSN_18299EE6E
    endif

		if (local24 >= local25)
        goto INSN_18299EE57
    endif
		local24 += local24
		local24 += 1

		INSN_18299EE57:
		  = local24.

		INSN_18299EE6E:

		if (local23 != 0)
        goto INSN_18299F165
    endif
		 += IDisposable
		local24 += 312
		local24 += constant46
		  = local24.

		System.Boolean boolean = local3.TryGetEntry()

		if (boolean == False)
        goto INSN_18299F12C
    endif

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.UI.ClanMenu_MemberEntry clickedEntry = enumeratorInstance.clickedEntry
		Unity.Entities.Entity userEntity = clickedEntry.UserEntity

		ProjectM.ClanRole componentData = .GetComponentData<ProjectM.ClanRole>(userEntity) //(Entity entity)
		ProjectM.ClanRoleEnum local33 = componentData.Value
		ulong local34 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		  = local34.

		ProjectM.ClanRole componentData2 = .GetComponentData<ProjectM.ClanRole>(local34) //(Entity entity)
		System.Boolean local37 = componentData2 > local33

		if (local33 >= 2)
        goto INSN_18299EFC2
    endif

		if (local37 == False)
        goto INSN_18299EF74
    endif
		System.Boolean local38 = componentData2 == 2

		INSN_18299EF74:
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<HandleMemberEntryClicked>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddContextMenuItem()

		INSN_18299EFC2:

		if (local33 == 0)
        goto INSN_18299EFF8
    endif

		if (local33 != 1)
        goto INSN_18299F04F
    endif
		  = action.
		System.Action action2 = new System.Action()

		INSN_18299EFF8:
		  = action2.
		System.Action action3 = new System.Action()

		action3..ctor(enumeratorInstance, {'<HandleMemberEntryClicked>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.AddContextMenuItem()

		INSN_18299F04F:
		  = action3.
		System.Action action4 = new System.Action()

		action4..ctor(enumeratorInstance, {'<HandleMemberEntryClicked>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.AddContextMenuItem()

		UnityEngine.Transform transform2 = .transform

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		System.Single single = mousePosition.z

		transform2.set_position()
		  = transform2.

		UnityEngine.GameObject gameObject2 = transform2.gameObject
		System.Int64 local55 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local55) //(GameObject gameObject, Boolean isActive)

		INSN_18299F12C:
		return
		throw new System.NullReferenceException()

		INSN_18299F14A:

		INSN_18299F152:
		throw new System.NullReferenceException()

		INSN_18299F15F:
		throw new System.NullReferenceException()

		INSN_18299F165:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnEditMottoConfirm()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.ClanMenu _Menu = this._Menu
		TMPro.TMP_InputField inClan_EditMottoInputField = _Menu.InClan_EditMottoInputField

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/EditClan>()
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		UnityEngine.GameObject inClan_EditMottoParent = _Menu2.InClan_EditMottoParent

		UnityEngine.GameObject gameObject = inClan_EditMottoParent.gameObject
		ulong local17 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local17) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ClanMenu _Menu3 = this._Menu
		LocalizedText inClan_ClanMottoText = _Menu3.InClan_ClanMottoText

		UnityEngine.GameObject gameObject2 = inClan_ClanMottoText.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void StopEditMotto()
		ProjectM.UI.ClanMenu _Menu = this._Menu
		UnityEngine.GameObject inClan_EditMottoParent = _Menu.InClan_EditMottoParent

		UnityEngine.GameObject gameObject = inClan_EditMottoParent.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		LocalizedText inClan_ClanMottoText = _Menu2.InClan_ClanMottoText

		UnityEngine.GameObject gameObject2 = inClan_ClanMottoText.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void AddContextMenuItem(StunLocalization.LocalizationKey text, System.Boolean interactable, System.Action onClick)
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass15_0 enumeratorInstance = new ProjectM.UI.ClanMenuMapper/<>c__DisplayClass15_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.UI.ClanMenu _Menu = this._Menu
		ProjectM.UI.ClanMenu/MemberContextMenuData memberContextMenu = _Menu.MemberContextMenu

		ProjectM.UI.ClanMenu_MemberContextMenuEntry clanMenu_MemberContextMenuEntry = UnityEngine.Object.Instantiate<ProjectM.UI.ClanMenu_MemberContextMenuEntry>()
		enumeratorInstance.instance = clanMenu_MemberContextMenuEntry
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		ProjectM.UI.ClanMenu_MemberContextMenuEntry instance = enumeratorInstance.instance
		ProjectM.UI.ClanMenu_MemberContextMenu entryParent = _Menu2.MemberContextMenu.EntryParent

		UnityEngine.Transform transform = entryParent.transform
		LocalizedText text = instance.Text

		text.Set()

		UnityEngine.Transform transform2 = instance.transform
		ulong local20 = 0

		transform2.SetParent(transform, local20) //(Transform parent, Boolean worldPositionStays)
		instance.<OnClick>k__BackingField = onClick
		ProjectM.UI.SimpleStunButton _Button = instance._Button

		_Button.interactable = interactable
		ProjectM.UI.ClanMenu_MemberContextMenuEntry instance2 = enumeratorInstance.instance
		System.Action onLeftClicked = instance2.OnLeftClicked
		System.Action action = new System.Action()

		action..ctor(enumeratorInstance, {'<AddContextMenuItem>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onLeftClicked, action) //(Delegate a, Delegate b)
		ulong local29 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18299E688
            endif
		endif
        
		instance2.OnLeftClicked = local29
		throw new System.NullReferenceException()

		INSN_18299E688:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void HandleMemberContextMenuEntryClicked(ProjectM.UI.ClanMenu_MemberContextMenuEntry entry)
		ProjectM.UI.SimpleStunButton _Button = entry._Button

		if ( != 0)
		    System.Action OnClick = entry.<OnClick>k__BackingField

		    OnClick.Invoke()
		    ProjectM.UI.ClanMenu _Menu = this._Menu
		    ProjectM.UI.ClanMenu_MemberContextMenu entryParent = _Menu.MemberContextMenu.EntryParent

		    UnityEngine.GameObject gameObject = entryParent.gameObject
		    ulong local10 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void ChangeRole(Unity.Entities.Entity userEntity, ProjectM.ClanRoleEnum role)
		System.Int32 local3 = role.value__

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(userEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/ChangeRole_Request>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void Kick(Unity.Entities.Entity userEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(userEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/Kick_Request>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnStopRunning()
		ProjectM.UI.ClanMenu_LeaveClanPopup _LeaveClanPopup = this._LeaveClanPopup
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LeaveClanPopup, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ClanMenu_LeaveClanPopup _LeaveClanPopup2 = this._LeaveClanPopup

		    UnityEngine.GameObject gameObject = _LeaveClanPopup2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup = this._InvitePlayerPopup
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_InvitePlayerPopup, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1829A03B9
        endif
		ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup2 = this._InvitePlayerPopup

		UnityEngine.GameObject gameObject2 = _InvitePlayerPopup2.gameObject

		UnityEngine.Object.Destroy(gameObject2) //(Object obj)

		INSN_1829A03B9:
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		ProjectM.UI.ClanMenu _Menu = this._Menu
		TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu.CreateOrEditClan_NameInputField

		if (createOrEditClan_NameInputField.m_AllowInput == False)
		    TMPro.TMP_InputField createOrEditClan_MottoInputField = _Menu.CreateOrEditClan_MottoInputField

		    if (createOrEditClan_MottoInputField.m_AllowInput == False)
		        TMPro.TMP_InputField inClan_EditMottoInputField = _Menu.InClan_EditMottoInputField

		        if (inClan_EditMottoInputField.m_AllowInput == False)
		            ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup = this._InvitePlayerPopup
		            TMPro.TMP_InputField playerNameInputField = _InvitePlayerPopup.PlayerNameInputField
		        else
		        endif
                

		        if (1 == 0)
                    goto INSN_18299EA30
                endif
		        keyFlags.value__ = constant11
		        return

		        INSN_18299EA30:
		        keyFlags.value__ = constant11
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Boolean AnyInputFieldFocused()
		ProjectM.UI.ClanMenu _Menu = this._Menu
		TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu.CreateOrEditClan_NameInputField

		if (createOrEditClan_NameInputField.m_AllowInput == False)
		    TMPro.TMP_InputField createOrEditClan_MottoInputField = _Menu.CreateOrEditClan_MottoInputField

		    if (createOrEditClan_MottoInputField.m_AllowInput == False)
		        TMPro.TMP_InputField inClan_EditMottoInputField = _Menu.InClan_EditMottoInputField

		        if (inClan_EditMottoInputField.m_AllowInput == False)
		            ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup = this._InvitePlayerPopup
		            TMPro.TMP_InputField playerNameInputField = _InvitePlayerPopup.PlayerNameInputField
		            System.Boolean m_AllowInput = playerNameInputField.m_AllowInput
		            return m_AllowInput
		        endif
                
		        return True
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 256
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local6 = 0

		ProjectM.TeamChecker local7 = ProjectM.TeamChecker.Create()
		System.Int64 local8 = 2
		System.Int32 local9 = local7._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void UpdateCreateOrEditClan()
		ProjectM.UI.ClanMenu _Menu = this._Menu

		if (this.State == 1)
		else
		endif
        
		LocalizedText createOrEditClan_CreateClanButtonText = _Menu.CreateOrEditClan_CreateClanButtonText

		createOrEditClan_CreateClanButtonText.Set()
		ProjectM.UI.ClanMenu _Menu2 = this._Menu

		if (this.State != 1)
            goto INSN_1829A1136
        endif

		INSN_1829A1136:
		LocalizedText createOrEditClan_HeaderText = _Menu2.CreateOrEditClan_HeaderText

		createOrEditClan_HeaderText.Set()
		ProjectM.UI.ClanMenu _Menu3 = this._Menu
		TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu3.CreateOrEditClan_NameInputField

		System.Boolean boolean = ProjectM.UI.InputFieldValidation.Validate()
		ProjectM.UI.ClanMenu _Menu4 = this._Menu
		TMPro.TMP_InputField createOrEditClan_MottoInputField = _Menu4.CreateOrEditClan_MottoInputField

		System.Boolean boolean2 = ProjectM.UI.InputFieldValidation.Validate()
		ProjectM.UI.ClanMenu _Menu5 = this._Menu
		LocalizedText createOrEditClan_NameInputFieldErrorText = _Menu5.CreateOrEditClan_NameInputFieldErrorText
		StunLocalization.LocalizedKeyValue[] local24 = new StunLocalization.LocalizedKeyValue[1]
		ProjectM.UI.ClanMenu _Menu6 = this._Menu

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		ulong local29 = 0
		local24[0] = constant25
		local24[0] = local30
		local24[0] = local31
		local24[0] = local32

		createOrEditClan_NameInputFieldErrorText.Set(local29, local24) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		ProjectM.UI.ClanMenu _Menu7 = this._Menu
		LocalizedText createOrEditClan_MottoInputFieldErrorText = _Menu7.CreateOrEditClan_MottoInputFieldErrorText
		StunLocalization.LocalizedKeyValue[] local36 = new StunLocalization.LocalizedKeyValue[1]
		ProjectM.UI.ClanMenu _Menu8 = this._Menu

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		ulong local41 = 0
		local36[0] = constant35
		local36[0] = local42
		local36[0] = local43
		local36[0] = local44

		createOrEditClan_MottoInputFieldErrorText.Set(local41, local36) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		ProjectM.UI.ClanMenu _Menu9 = this._Menu
		ProjectM.UI.SimpleStunButton createOrEditClan_CreateClanButton = _Menu9.CreateOrEditClan_CreateClanButton

		createOrEditClan_CreateClanButton.interactable = boolean2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void UpdateInClan(ProjectM.TeamChecker teamChecker)
		ulong local3 = 0
		System.Int64 local4 = 148
		ulong local5 = 0
		System.Int64 local6 = 128
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 392
		ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0 local11 = new ProjectM.UI.ClanMenuMapper/<>c__DisplayClass25_0()
		ulong local12 = 0

		local11..ctor()
		System.Int32 2 = 2
		local11.teamChecker = constant36
		System.Int32 local13 = teamChecker._GetUnitTeam.m_TypeIndex
		local11.teamChecker = local13



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void NoClan_HandleCreateClanClicked()
		System.Int32 1 = 1

		this.SetState(1) //(ClanMenuState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void CreateClan_HandleCancelClicked()
		ulong local2 = 0

		this.SetState(local2) //(ClanMenuState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void InClan_HandleEditClicked()
		ulong local1 = 0
		ProjectM.UI.ClanMenu _Menu = this._Menu
		UnityEngine.GameObject inClan_EditMottoParent = _Menu.InClan_EditMottoParent

		UnityEngine.GameObject gameObject = inClan_EditMottoParent.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		LocalizedText inClan_ClanMottoText = _Menu2.InClan_ClanMottoText

		UnityEngine.GameObject gameObject2 = inClan_ClanMottoText.gameObject
		ulong local12 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local12) //(GameObject gameObject, Boolean isActive)

		ProjectM.ClanTeam component = .GetComponent<ProjectM.ClanTeam>()
		ProjectM.UI.ClanMenu _Menu3 = this._Menu
		Unity.Collections.FixedString64 motto = component.Motto
		  = component.
		System.Byte byte0014 = component.Motto.bytes.offset0016.byte0014
		System.Byte byte00142 = component.Motto.bytes.offset0032.byte0014
		TMPro.TMP_InputField inClan_EditMottoInputField = _Menu3.InClan_EditMottoInputField

		System.String string = .ToString()

		inClan_EditMottoInputField.SetTextWithoutNotify(string) //(String input)
		ProjectM.UI.ClanMenu _Menu4 = this._Menu
		TMPro.TMP_InputField inClan_EditMottoInputField2 = _Menu4.InClan_EditMottoInputField

		inClan_EditMottoInputField2.Select()
		ProjectM.UI.ClanMenu _Menu5 = this._Menu
		TMPro.TMP_InputField inClan_EditMottoInputField3 = _Menu5.InClan_EditMottoInputField

		inClan_EditMottoInputField3.ActivateInputField()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void InClan_HandleLeaveClicked()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.ClanTeam componentData = .GetComponentData<ProjectM.ClanTeam>()
		  = componentData.
		  = componentData.
		  = componentData.
		Unity.Collections.FixedString64 motto = componentData.Motto
		  = componentData.
		System.Byte byte0014 = componentData.Motto.bytes.offset0016.byte0014
		System.Byte byte00142 = componentData.Motto.bytes.offset0032.byte0014
		System.Guid clanGuid = componentData.ClanGuid
		System.Int32 tjena = componentData.Tjena

		System.String string = .ToString()
		ProjectM.UI.ClanMenu_LeaveClanPopup _LeaveClanPopup = this._LeaveClanPopup
		System.Action action = new System.Action()

		action..ctor(this, {'<InClan_HandleLeaveClicked>b__29_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_LeaveClanPopup.Show(string, action) //(T data, Action confirmAction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void InClan_InvitePlayerClicked()
		ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup = this._InvitePlayerPopup
		System.Action action = new System.Action()

		action..ctor(this, {'<InClan_InvitePlayerClicked>b__30_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_InvitePlayerPopup.Show(action) //(Action confirmAction)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void CreateClan_HandleCreateClanClicked()
		ProjectM.UI.ClanMenu _Menu = this._Menu
		TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu.CreateOrEditClan_NameInputField
		System.String m_Text = createOrEditClan_NameInputField.m_Text
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern(m_Text, "[
        	]+", 2) //(String& input, String regexPattern, RegexOptions options)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		TMPro.TMP_InputField createOrEditClan_MottoInputField = _Menu2.CreateOrEditClan_MottoInputField

		Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString642.
		System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/CreateClan_Request>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void SetState(ProjectM.UI.ClanMenuState state)
		System.Int32 local2 = state.value__
		ProjectM.UI.ClanMenu _Menu = this._Menu
		this.State = local2
		ProjectM.UI.ClanMenu/StateToView[] views = _Menu.Views
		ulong local5 = 0
		System.Int32 length = views.Length

		if (local5 < length)
		    local5 += 2
		    ulong local8 = 0
		    local5 += local5

		    StunShared.UI.UIHelper.SetActive(local5, local8) //(GameObject gameObject, Boolean isActive)
		    local5 += 1
		endif
        
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		ProjectM.UI.ClanMenu/StateToView[] views2 = _Menu2.Views
		System.Int32 length2 = views2.Length

		while (local5 < length2)
		    local5 += 2
		    local5 += local5

		    if ("{il2cpp array field local10->}" != local2)
		        local5 += 1
		    endwhile
            
		    goto INSN_1829A0782
            

		    StunShared.UI.UIHelper.SetActive()

		    INSN_1829A0782:

		    if (local2 != 1)
                goto INSN_1829A07EF
            endif
		    ProjectM.UI.ClanMenu _Menu3 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu3.CreateOrEditClan_NameInputField

		    createOrEditClan_NameInputField.text = ""
		    ProjectM.UI.ClanMenu _Menu4 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_MottoInputField = _Menu4.CreateOrEditClan_MottoInputField

		    createOrEditClan_MottoInputField.text = ""
		    ProjectM.UI.ClanMenu _Menu5 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField2 = _Menu5.CreateOrEditClan_NameInputField

		    createOrEditClan_NameInputField2.Select()

		    INSN_1829A07EF:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.ClanMenu_MemberEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.ClanMenu_MemberEntry/Data>()

		list..ctor()
		this._ClanMembers = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <OnStartRunning>b__11_0(Unity.Entities.Entity entity, ProjectM.UI.ClanMenu menu)
		ProjectM.UI.ClanMenu _Menu = this._Menu
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Menu, local5) //(Object x, Object y)

		if (boolean == False)
		    this._Menu = menu
		    ProjectM.UI.ClanMenu _Menu2 = this._Menu
		    ProjectM.UI.SimpleStunButton noClan_CreateClanButton = _Menu2.NoClan_CreateClanButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = noClan_CreateClanButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'NoClan_HandleCreateClanClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu3 = this._Menu
		    ProjectM.UI.SimpleStunButton createOrEditClan_CreateClanButton = _Menu3.CreateOrEditClan_CreateClanButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = createOrEditClan_CreateClanButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'CreateClan_HandleCreateClanClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu4 = this._Menu
		    ProjectM.UI.SimpleStunButton createOrEditClan_CancelButton = _Menu4.CreateOrEditClan_CancelButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = createOrEditClan_CancelButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		    unityAction3..ctor(this, {'CreateClan_HandleCancelClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu5 = this._Menu
		    ProjectM.UI.SimpleStunButton inClan_LeaveClanButton = _Menu5.InClan_LeaveClanButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = inClan_LeaveClanButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		    unityAction4..ctor(this, {'InClan_HandleLeaveClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu6 = this._Menu
		    ProjectM.UI.SimpleStunButton inClan_EditClanButton = _Menu6.InClan_EditClanButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = inClan_EditClanButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		    unityAction5..ctor(this, {'InClan_HandleEditClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu7 = this._Menu
		    ProjectM.UI.SimpleStunButton inClan_InvitePlayerButton = _Menu7.InClan_InvitePlayerButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = inClan_InvitePlayerButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		    unityAction6..ctor(this, {'InClan_InvitePlayerClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		    ProjectM.UI.ClanMenu _Menu8 = this._Menu
		    ProjectM.UI.SimpleStunButton createOrEditClan_CreateClanButton2 = _Menu8.CreateOrEditClan_CreateClanButton

		    LocalizedText componentInChildren = createOrEditClan_CreateClanButton2.GetComponentInChildren<LocalizedText>()
		    _Menu8.CreateOrEditClan_CreateClanButtonText = componentInChildren
		    ProjectM.UI.ClanMenu _Menu9 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu9.CreateOrEditClan_NameInputField
		    System.Int32 1 = 1

		    createOrEditClan_NameInputField.lineLimit = 1
		    ProjectM.UI.ClanMenu _Menu10 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField2 = _Menu10.CreateOrEditClan_NameInputField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = createOrEditClan_NameInputField2.m_OnValueChanged

		    m_OnValueChanged.RemoveAllListeners()
		    ProjectM.UI.ClanMenu _Menu11 = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField3 = _Menu11.CreateOrEditClan_NameInputField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = createOrEditClan_NameInputField3.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.String> unityAction7 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction7..ctor(this, {'<OnStartRunning>b__11_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged2.AddListener(unityAction7) //(UnityAction`1 call)
		    ulong local58 = 0

		    this.SetState(local58) //(ClanMenuState state)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <OnStartRunning>b__11_4(System.String x)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    ProjectM.UI.ClanMenu _Menu = this._Menu
		    TMPro.TMP_InputField createOrEditClan_NameInputField = _Menu.CreateOrEditClan_NameInputField

		    createOrEditClan_NameInputField.SetTextWithoutNotify()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <OnStartRunning>b__11_1(System.String _)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.ClanMenu _Menu = this._Menu
		TMPro.TMP_InputField inClan_EditMottoInputField = _Menu.InClan_EditMottoInputField

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/EditClan>()
		ProjectM.UI.ClanMenu _Menu2 = this._Menu
		UnityEngine.GameObject inClan_EditMottoParent = _Menu2.InClan_EditMottoParent

		UnityEngine.GameObject gameObject = inClan_EditMottoParent.gameObject
		ulong local18 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local18) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ClanMenu _Menu3 = this._Menu
		LocalizedText inClan_ClanMottoText = _Menu3.InClan_ClanMottoText

		UnityEngine.GameObject gameObject2 = inClan_ClanMottoText.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <OnStartRunning>b__11_2(System.Int32 itemIndex)

		this.HandleMemberEntryClicked(itemIndex) //(Int32 itemIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <OnStartRunning>b__11_3(System.Int32 itemIndex)

		this.HandleMemberEntryClicked(itemIndex) //(Int32 itemIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <InClan_HandleLeaveClicked>b__29_0()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity clanEntity = this.ClanEntity

		ProjectM.Network.NetworkId component = base.GetComponent<ProjectM.Network.NetworkId>(clanEntity) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/LeaveClan>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void <InClan_InvitePlayerClicked>b__30_0()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.ClanMenu_InvitePlayerPopup _InvitePlayerPopup = this._InvitePlayerPopup
		TMPro.TMP_InputField playerNameInputField = _InvitePlayerPopup.PlayerNameInputField

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Client/InvitePlayerToClan>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ClanMenu>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local19 = 0

		jobRunWithoutJobSystemDelegate..ctor(local19, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ClanMenuMapper/ProjectM.UI.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant46 = 1
		ulong local23 = 0
		ulong local24 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindClanMembers", {'constant46' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindClanMembers_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ClanMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanMenuMapper
	static System.Void Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_0000072B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


