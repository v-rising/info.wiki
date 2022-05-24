Type: DurabilityUISystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityUISystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = orCreateSystem

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityUISystem
	System.Void OnUpdate()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ulong local4 = 0
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.DurabilityParent _DurabilityParent = this._DurabilityParent
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_DurabilityParent, local11) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		        ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		          = uIComponents2.
		          = uIComponents2.

		        ProjectM.UI.DurabilityParent durabilityParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.DurabilityParent>()
		        this._DurabilityParent = durabilityParent
		    endif
            
		    ProjectM.UI.DurabilityParent _DurabilityParent2 = this._DurabilityParent
		    ulong local17 = 0
		    ulong local18 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(_DurabilityParent2, local18) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_18125EE31
            endif
		    ProjectM.UI.DurabilityParent _DurabilityParent3 = this._DurabilityParent

		    UnityEngine.GameObject gameObject = _DurabilityParent3.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy == False)
                goto INSN_18125EE31
            endif
		    System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data> _DurabilityDatas = this._DurabilityDatas

		    _DurabilityDatas.Clear()
		    ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem

		    System.Boolean hasLocalControlled = .HasLocalControlled

		    if (hasLocalControlled == False)
                goto INSN_18125EE0C
            endif
		    ProjectM.UI.UIDataSystem _UIDataSystem4 = this._UIDataSystem
		    Unity.Entities.Entity controlledEntity = _UIDataSystem4.LocalUser.ControlledEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>(entityManager, controlledEntity, local17) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean4 == False)
                goto INSN_18125EE0C
            endif

		    System.Boolean boolean5 = entityManager.TryGetSyncedEntity(controlledEntity) //(Entity& entity)
		    ulong local36 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    ulong local39 = 0

		    ..ctor(local36) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent4 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean6 = _DurabilityParent4.TryGetSyncedEntity()
		    ulong local49 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    ulong local52 = 0

		    ..ctor(local49) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable2 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent5 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean7 = _DurabilityParent5.TryGetSyncedEntity()
		    ulong local62 = 0

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    ulong local65 = 0

		    this..ctor(local62) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable3 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent6 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean8 = _DurabilityParent6.TryGetSyncedEntity()
		    ulong local75 = 0

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		    ulong local77 = 0

		    this..ctor(local75) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable4 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent7 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean9 = _DurabilityParent7.TryGetSyncedEntity()
		    ulong local88 = 0

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		    ulong local90 = 0

		    this..ctor(local88) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable5 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent8 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean10 = _DurabilityParent8.TryGetSyncedEntity()
		    ulong local101 = 0

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager
		    ulong local104 = 0

		    this..ctor(local101) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable6 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent9 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean11 = _DurabilityParent9.TryGetSyncedEntity()
		    ulong local114 = 0

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager
		    ulong local117 = 0

		    this..ctor(local114) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable7 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent10 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    System.Boolean boolean12 = _DurabilityParent10.TryGetSyncedEntity()
		    ulong local127 = 0

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		    ulong local130 = 0

		    this..ctor(local127) //(T value)

		    System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable8 = ProjectM.UI.GameplayHelper.TryGetDurability()
		    ProjectM.UI.DurabilityParent _DurabilityParent11 = this._DurabilityParent

		    ProjectM.UI.DurabilityUISystem.TrySetupDurability()

		    INSN_18125EE0C:
		    ProjectM.UI.DurabilityParent _DurabilityParent12 = this._DurabilityParent
		    ProjectM.UI.GridSelectionGroup`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data> durabilitySelectionGroup = _DurabilityParent12.DurabilitySelectionGroup
		    ulong local140 = 0
		    System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data> _DurabilityDatas2 = this._DurabilityDatas

		    durabilitySelectionGroup.Refresh(_DurabilityDatas2, local140) //(List`1 entries, Boolean selectOnMouseDown)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityUISystem
	static System.Void TrySetupDurability(ProjectM.UI.DurabilityParent durabilityParent, System.Nullable`1<ProjectM.UI.DurabilityInfo> durabilityInfo, UnityEngine.Sprite damagedSprite, System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data> durabilityDatas)
		ulong local4 = 0

		if ( != local4)

		    T value = .Value
		      = .

		    T value2 = .Value
		    System.Single durabilityThreshold_Damaged = durabilityParent.DurabilityThreshold_Damaged

		    if (durabilityThreshold_Damaged == )
		    else
		        System.Single durabilityThreshold_HeavyDamaged = durabilityParent.DurabilityThreshold_HeavyDamaged
		        UnityEngine.Color durabilityColor_HeavyDamaged = durabilityParent.DurabilityColor_HeavyDamaged
		    endif
            

		    durabilityDatas.Add()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityUISystem
	System.Void .ctor()
		System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data>()

		list..ctor()
		this._DurabilityDatas = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DurabilityUISystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


