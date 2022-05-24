Type: CharacterScreenCraftingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterScreenCraftingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterScreenCraftingSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.ScreenCraftingParent _ScreenCrafting = this._ScreenCrafting
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_ScreenCrafting, local10) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		        ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		          = uIComponents2.
		          = uIComponents2.

		        ProjectM.UI.ScreenCraftingParent screenCraftingParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ScreenCraftingParent>()
		        this._ScreenCrafting = screenCraftingParent
		    endif
            
		    ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem

		    System.Boolean hasLocalUser = .HasLocalUser

		    if (hasLocalUser == False)
                goto INSN_1810F451E
            endif
		    ProjectM.UI.UIDataSystem _UIDataSystem4 = this._UIDataSystem

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.QueuedWorkstationCraftAction>()

		    if (boolean3 == False)
                goto INSN_1810F451E
            endif
		    ulong local24 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = this.GetBuffer<ProjectM.QueuedWorkstationCraftAction>(local24) //(Entity entity)

		    System.Int32 length = this.Length

		    if (length <= 0)
                goto INSN_1810F451E
            endif

		    T item = this.Item
		      = .
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    System.Boolean boolean4 = this.TryGetValue()
		    ulong local33 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer2 = this.GetBuffer<ProjectM.RecipeOutputBuffer>(local33) //(Entity entity)
		    ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry
		    ulong local39 = 0

		    ProjectM.RecipeOutputBuffer item2 = _GameDataSystem2.Item
		    ProjectM.PrefabGUID local41 = item2.Guid

		    System.Boolean boolean5 = _GameDataSystem2.TryGet<ProjectM.ManagedItemData>()
		    ProjectM.UI.ScreenCraftingParent _ScreenCrafting2 = this._ScreenCrafting

		    _ScreenCrafting2.SetData()
		    System.Int64 local44 = 1

		    INSN_1810F451E:
		    ProjectM.UI.ScreenCraftingParent _ScreenCrafting3 = this._ScreenCrafting

		    _ScreenCrafting3.SetActive(local44) //(Boolean state)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterScreenCraftingSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterScreenCraftingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


