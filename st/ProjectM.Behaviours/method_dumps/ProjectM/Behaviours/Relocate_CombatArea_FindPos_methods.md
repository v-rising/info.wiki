Type: Relocate_CombatArea_FindPos


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CombatArea_FindPos
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant1 == 0)
		endif
        

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> targetEntityRegister = this.TargetEntityRegister
		System.Single single = float3.z

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(targetEntityRegister) //(SharedField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_180CFA10D
        endif

		T item = .Item
		  = .

		INSN_180CFA10D:

		T item2 = .Item
		  = .

		T item3 = .Item
		ulong local14 = 0
		  = .

		System.Boolean boolean2 = ProjectM.Behaviours.BehaviourTreeUtility.TryGetRandomTileInArea()

		if (boolean2 == False)
            goto INSN_180CFA25C
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single minAngle = this.MinAngle

		if (minAngle <= single)
            goto INSN_180CFA267
        endif

		INSN_180CFA25C:
		local14 += 1

		INSN_180CFA267:

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_180CFA2EB
        endif
		return 1

		INSN_180CFA2EB:
		ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> outRegister = this.OutRegister

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		System.Int32 local26 = outRegister.BlackboardIndex
		System.Single single2 = float32.z

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ulong local28 = 0
		return local28


