Type: AbilityBarParentMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local4 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.AbilityBarParentBinderSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.AbilityBarParentBinderSystem>()
		this._AbilityBarParentBinderSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentMapper
	System.Void OnUpdate()
		ulong local2 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.AbilityBarParent abilityBar = _UIDataSystem.UI.AbilityBar
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(abilityBar, local6) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    Unity.Entities.Entity characterEntity = _UIDataSystem2.LocalUser.CharacterEntity

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Energy>(entityManager, characterEntity, local5) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        entityManager..ctor(characterEntity) //(T value)
		    endif
            
		    ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		    ProjectM.InputSystem _InputSystem = this._InputSystem
		    ProjectM.UI.AbilityBarParent abilityBar2 = _UIDataSystem3.UI.AbilityBar

		    _InputSystem.GetKeyInputMap()
		    TMPro.TMP_Text actionWheelReminderKeybindText = abilityBar2.ActionWheelReminderKeybindText

		    actionWheelReminderKeybindText.set_text()
		    ProjectM.UI.AbilityBarParentBinderSystem _AbilityBarParentBinderSystem = this._AbilityBarParentBinderSystem
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries = _AbilityBarParentBinderSystem.<Entries>k__BackingField

		    if (local2 >= )
                goto INSN_180D766A0
            endif
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry> entries = abilityBar2.Entries

		    if (local2 >= )
                goto INSN_180D766A0
            endif
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries2 = _AbilityBarParentBinderSystem.<Entries>k__BackingField
		    ulong local23 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = Entries2._items
		    T t = _items[local2]
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry> entries2 = abilityBar2.Entries

		    _items.SetData()
		    ProjectM.UI.AbilityBarParentBinderSystem _AbilityBarParentBinderSystem2 = this._AbilityBarParentBinderSystem
		    local2 += 1
		    local2 += 64

		    INSN_180D766A0:
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries3 = _AbilityBarParentBinderSystem2.<Entries>k__BackingField
		    System.Int32 _size = Entries3._size
		    System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry> entries3 = abilityBar2.Entries
		    System.Int32 _size2 = entries3._size

		    if (_size >= _size2)
                goto INSN_180D766FE
            endif
		    ulong local33 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = entries3._items

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.AbilityBarEntry>()
		    _size += 1
		    local2 += 8
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


