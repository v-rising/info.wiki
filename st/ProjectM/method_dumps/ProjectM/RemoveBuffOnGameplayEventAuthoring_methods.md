Type: RemoveBuffOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveBuffOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.RemoveBuffOnGameplayEvent>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.RemoveBuffOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.RemoveBuffOnGameplayEvent>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.RemoveBuffOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.RemoveBuffOnGameplayEvent>(entity) //(Entity entity)
		endif
        

		System.Int32 length = conditional.Length

		System.Int32 int322 = conditional.Add()

		System.Boolean boolean2 = conditional.HasComponent<ProjectM.RemoveBuffOnGameplayEventEntry>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_184A02D93
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.RemoveBuffOnGameplayEventEntry> dynamicBuffer2 = conditional.AddBuffer<ProjectM.RemoveBuffOnGameplayEventEntry>(entity) //(Entity entity)

		INSN_184A02D93:

		Unity.Entities.DynamicBuffer`1<ProjectM.RemoveBuffOnGameplayEventEntry> buffer2 = conditional.GetBuffer<ProjectM.RemoveBuffOnGameplayEventEntry>(entity) //(Entity entity)
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray buffs = this.Buffs

		System.Int32 length2 = buffs.Length

		if (local5 >= length2)
            goto INSN_184A02E5C
        endif
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray buffs2 = this.Buffs

		ProjectM.RemoveBuffOnGameplayEventEntry_Editor item = buffs2.Item
		ProjectM.PrefabGuidComponent buff = item.Buff
		ulong local24 = 0

		System.Int32 guidHash = buff.GuidHash

		System.Int32 int323 = buff.Add(local24) //(T elem)
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray buffs3 = this.Buffs
		local5 += 1

		if (buffs3 != 0)
            goto INSN_184A02DC0
        endif

		INSN_184A02E5C:
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffCategoriesArray buffCategories = this.BuffCategories

		System.Int32 length3 = buffCategories.Length

		if (local5 >= length3)
            goto INSN_184A02EE6
        endif
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffCategoriesArray buffCategories2 = this.BuffCategories

		ProjectM.RemoveBuffCategoryOnGameplayEventEntry_Editor item2 = buffCategories2.Item

		System.Int32 int324 = buffCategories2.Add(local5) //(T elem)
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffCategoriesArray buffCategories3 = this.BuffCategories
		local5 += 1

		INSN_184A02EE6:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveBuffOnGameplayEventAuthoring
	System.String GetHeaderName()
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray buffs = this.Buffs

		System.Int32 length = buffs.Length
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray buffs2 = this.Buffs

		if (length != 1)

		    System.Int32 length2 = buffs2.Length
		    string local5 = length2 <= 1 ? "Remove Buff (NO BUFF)" : "Remove Buff (Multiple buffs)"
		    return local5
		endif
        
		ulong local6 = 0

		ProjectM.RemoveBuffOnGameplayEventEntry_Editor item = buffs2.Item

		if (item == 0)
            goto INSN_184A02FFD
        endif

		INSN_184A02FFD:
		ulong local9 = 0
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(local9, local11) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184A0303F
        endif

		System.String name = local9.name

		INSN_184A0303F:

		System.String string = System.String.Concat("Remove Buff (", "MISSING BUFF", ")") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RemoveBuffOnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


