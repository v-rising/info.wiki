Type: MountSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnStartRunning()

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.MountSubMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void SetRandomHorseName()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<SetRandomHorseName>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.MountSubMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnStopRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InventorySubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant18

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass12_0 enumeratorInstance = new ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass12_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem
		ulong local8 = 0

		[instruction error - managed method being called is null]
		enumeratorInstance.target = orCreateSystem

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.MountSubMenu>()
		Unity.Entities.Entity target = enumeratorInstance.target
		this._Target = target
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	UnityEngine.Color GetGradiantColor(System.Single value, Unity.Mathematics.float2 valueSpan)
		ulong local3 = 0
		this. = local3
		this. = local3
		System.Single local4 = value * 0.5

		this..ctor(local4, local4, local4) //(Single r, Single g, Single b)
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	ProjectM.Network.NetworkId GetTargetInventory()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	ProjectM.Network.NetworkId GetTargetFeedableInventory()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Target = this._Target

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.FeedableInventory>(entityManager, _Target, local1) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager2, syncedEntityOrNull, local1) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)
		        return local1
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list..ctor()
		this._ItemSlotDatas = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void <OnStartRunning>b__7_0(Unity.Entities.Entity menuEntity, ProjectM.UI.MountSubMenu menu)
		ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0 enumeratorInstance = new ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.menu = menu
		ProjectM.UI.MountSubMenu menu = enumeratorInstance.menu
		ProjectM.UISoundMapping soundMapping = menu.SoundMapping
		this._SoundMapping = soundMapping

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.UI.MountSubMenu menu2 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = menu2.InventorySelectionGroup
		System.Func`1<ProjectM.Network.NetworkId> func = new System.Func`1<ProjectM.Network.NetworkId>()

		func..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UISoundMapping _SoundMapping = this._SoundMapping
		ulong local13 = 0

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag(entityManager, inventorySelectionGroup, func, _SoundMapping) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getFromInventory, UISoundMapping soundMapping)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		ProjectM.UI.MountSubMenu menu3 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup2 = menu3.InventorySelectionGroup
		System.Func`1<ProjectM.Network.NetworkId> func2 = new System.Func`1<ProjectM.Network.NetworkId>()

		func2..ctor(this, {'GetTargetInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UISoundMapping _SoundMapping2 = this._SoundMapping

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag(entityManager2, inventorySelectionGroup2, func2, _SoundMapping2) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getToInventory, UISoundMapping soundMapping)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		ProjectM.UI.MountSubMenu menu4 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> feedInventorySelectionGroup = menu4.FeedInventorySelectionGroup
		System.Func`1<ProjectM.Network.NetworkId> func3 = new System.Func`1<ProjectM.Network.NetworkId>()

		func3..ctor(this, {'GetTargetFeedableInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UISoundMapping _SoundMapping3 = this._SoundMapping

		ProjectM.UI.InventoryDragHelper.SetupInventoryBeginDrag(entityManager3, feedInventorySelectionGroup, func3, _SoundMapping3) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getFromInventory, UISoundMapping soundMapping)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ProjectM.UI.MountSubMenu menu5 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> feedInventorySelectionGroup2 = menu5.FeedInventorySelectionGroup
		System.Func`1<ProjectM.Network.NetworkId> func4 = new System.Func`1<ProjectM.Network.NetworkId>()

		func4..ctor(this, {'GetTargetFeedableInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UISoundMapping _SoundMapping4 = this._SoundMapping

		ProjectM.UI.InventoryDragHelper.SetupInventoryEndDrag(entityManager4, feedInventorySelectionGroup2, func4, _SoundMapping4) //(EntityManager entityManager, GridSelectionGroup`2 inventorySelectionGroup, Func`1 getToInventory, UISoundMapping soundMapping)
		ProjectM.UI.MountSubMenu menu6 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton openTagEditButton = menu6.OpenTagEditButton
		ulong local35 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(openTagEditButton, local35) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.MountSubMenu menu7 = enumeratorInstance.menu
		    ProjectM.UI.SimpleStunButton openTagEditButton2 = menu7.OpenTagEditButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = openTagEditButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(enumeratorInstance, {'<OnStartRunning>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)
		endif
        
		ProjectM.UI.MountSubMenu menu8 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton saveTagButton = menu8.SaveTagButton
		ulong local46 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(saveTagButton, local46) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18082BA02
        endif
		ProjectM.UI.MountSubMenu menu9 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton saveTagButton2 = menu9.SaveTagButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = saveTagButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(enumeratorInstance, {'<OnStartRunning>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		INSN_18082BA02:
		ProjectM.UI.MountSubMenu menu10 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton tagRandomButton = menu10.TagRandomButton
		ulong local57 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(tagRandomButton, local57) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_18082BAA4
        endif
		ProjectM.UI.MountSubMenu menu11 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton tagRandomButton2 = menu11.TagRandomButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = tagRandomButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'SetRandomHorseName' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)

		INSN_18082BAA4:
		ProjectM.UI.MountSubMenu menu12 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton closeTagEditButton = menu12.CloseTagEditButton
		ulong local68 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(closeTagEditButton, local68) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18082BB46
        endif
		ProjectM.UI.MountSubMenu menu13 = enumeratorInstance.menu
		ProjectM.UI.SimpleStunButton closeTagEditButton2 = menu13.CloseTagEditButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = closeTagEditButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(enumeratorInstance, {'<OnStartRunning>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)

		INSN_18082BB46:
		ProjectM.UI.MountSubMenu menu14 = enumeratorInstance.menu
		TMPro.TMP_InputField tagEditInputField = menu14.TagEditInputField
		ulong local79 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(tagEditInputField, local79) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18082BC78
        endif
		ProjectM.UI.MountSubMenu menu15 = enumeratorInstance.menu
		TMPro.TMP_InputField tagEditInputField2 = menu15.TagEditInputField
		System.Int32 1 = 1

		tagEditInputField2.lineLimit = 1
		ProjectM.UI.MountSubMenu menu16 = enumeratorInstance.menu
		TMPro.TMP_InputField tagEditInputField3 = menu16.TagEditInputField
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = tagEditInputField3.m_OnSubmit
		UnityEngine.Events.UnityAction`1<System.String> unityAction5 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction5..ctor(enumeratorInstance, {'<OnStartRunning>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnSubmit.AddListener(unityAction5) //(UnityAction`1 call)
		ProjectM.UI.MountSubMenu menu17 = enumeratorInstance.menu
		TMPro.TMP_InputField tagEditInputField4 = menu17.TagEditInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = tagEditInputField4.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction6 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction6..ctor(enumeratorInstance, {'<OnStartRunning>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction6) //(UnityAction`1 call)

		INSN_18082BC78:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void <SetRandomHorseName>b__8_0(Unity.Entities.Entity menuEntity, ProjectM.UI.MountSubMenu menu)
		UnityEngine.TextAsset randomHorseNames = menu.RandomHorseNames

		System.String text = randomHorseNames.text
		System.Char[] local6 = new System.Char[2]
		local6[0] = 10
		local6[0] = 13

		System.String[] stringArray = text.Split()
		System.Int32 length = stringArray.Length

		if (length != 0)
		    Unity.Mathematics.Random _Random = this._Random
		    System.UInt32 local11 = _Random.state
		    System.UInt32 local12 = _Random.state
		    this._Random = local11
		    System.UInt32 local13 = local12 * length
		    TMPro.TMP_InputField tagEditInputField = menu.TagEditInputField
		    System.String string = stringArray[local13]

		    tagEditInputField.text = string
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper
	System.Void OnCreateForCompiler()

		this.OnStopRunning()
		return


