Type: RepairstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.RepairstationSubMenuMapper/<>c__DisplayClass3_0 enumeratorInstance = new ProjectM.UI.RepairstationSubMenuMapper/<>c__DisplayClass3_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = existingSystem

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.RepairstationSubMenu>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper
	System.Boolean RequirementsFulfilled(Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> requirements, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.RepairRequirementBuffer current = .Current
		    ProjectM.PrefabGUID local11 = current.ItemGuid

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()

		    if (boolean2 == False)
		        ulong local13 = 0
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_18273DCA3
            endif

		    if (local4 == 0)
                goto INSN_18273DC87
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 69)
                goto INSN_18273DC89
            endif

		    INSN_18273DC87:

		    INSN_18273DC89:
		    return True

		    INSN_18273DCA3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data>()

		list..ctor()
		this._RequirementDatas = list
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list2..ctor()
		this._InputDatas = list2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


