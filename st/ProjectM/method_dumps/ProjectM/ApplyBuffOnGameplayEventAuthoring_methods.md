Type: ApplyBuffOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyBuffOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int32 = conditional.Convert(entity, dstManager) //(Entity entity, EntityManager entityManager)
		ulong local12 = 0

		if (this.OverrideDuration != local12)

		    conditional..ctor(entity) //(T value)
		endif
        

		System.Boolean boolean = conditional.HasComponent<ProjectM.ApplyBuffOnGameplayEvent>(entity) //(Entity entity)

		if (boolean != False)
            goto INSN_184934987
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ApplyBuffOnGameplayEvent> dynamicBuffer = conditional.AddBuffer<ProjectM.ApplyBuffOnGameplayEvent>(entity) //(Entity entity)

		INSN_184934987:

		Unity.Entities.DynamicBuffer`1<ProjectM.ApplyBuffOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.ApplyBuffOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 length = conditional.Length

		System.Int32 int322 = conditional.Add()

		System.Boolean boolean2 = conditional.HasComponent<ProjectM.ApplyBuffOnGameplayEventEntry>(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_184934A07
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.ApplyBuffOnGameplayEventEntry> dynamicBuffer2 = conditional.AddBuffer<ProjectM.ApplyBuffOnGameplayEventEntry>(entity) //(Entity entity)

		INSN_184934A07:

		Unity.Entities.DynamicBuffer`1<ProjectM.ApplyBuffOnGameplayEventEntry> buffer2 = conditional.GetBuffer<ProjectM.ApplyBuffOnGameplayEventEntry>(entity) //(Entity entity)
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray buffs = this.Buffs

		System.Int32 length2 = buffs.Length

		if (local5 >= length2)
            goto INSN_184934A99
        endif
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray buffs2 = this.Buffs

		ProjectM.ApplyBuffOnGameplayEventEntry_Editor item = buffs2.Item
		ProjectM.PrefabGuidComponent buff = item.Buff
		ulong local28 = 0

		System.Int32 guidHash = buff.GuidHash

		System.Int32 int323 = buff.Add(local28) //(T elem)
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray buffs3 = this.Buffs
		local5 += 1

		INSN_184934A99:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyBuffOnGameplayEventAuthoring
	System.String GetHeaderName()
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray buffs = this.Buffs

		System.Int32 length = buffs.Length
		ProjectM.ApplyBuffOnGameplayEventAuthoring/BuffsArray buffs2 = this.Buffs

		if (length != 1)

		    System.Int32 length2 = buffs2.Length
		    string local5 = length2 <= 1 ? "Apply Buff (NO BUFF)" : "Apply Buff (Multiple buffs)"
		    return local5
		endif
        
		ulong local6 = 0

		ProjectM.ApplyBuffOnGameplayEventEntry_Editor item = buffs2.Item

		if (item == 0)
            goto INSN_184934BAD
        endif

		INSN_184934BAD:
		ulong local9 = 0
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(local9, local11) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184934BEF
        endif

		System.String name = local9.name

		INSN_184934BEF:

		System.String string = System.String.Concat("Apply Buff (", "MISSING BUFF", ")") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyBuffOnGameplayEventAuthoring
	System.Void .ctor()
		this.Stacks = 1

		base..ctor()
		return


