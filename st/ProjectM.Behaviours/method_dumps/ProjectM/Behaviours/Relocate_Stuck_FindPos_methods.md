Type: Relocate_Stuck_FindPos


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_Stuck_FindPos
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    T item3 = .Item

		    T item4 = .Item

		    System.Single single = Unity.Mathematics.math.distance()

		    [instruction error - managed method being called is null]

		    if (item4 == 0)
		    endif
            
		    ulong local16 = 0

		    Unity.Mathematics.Random random = jobData.GetRandom()
		    System.UInt32 local19 = random.state
		    System.UInt32 local20 = random.state

		    jobData.SetRandom()

		    System.Boolean boolean2 = ProjectM.Behaviours.BehaviourTreeUtility.TryFindFirstWalkable()

		    if (boolean2 == False)
                goto INSN_180CFAE0D
            endif

		    System.Single single2 = Unity.Mathematics.math.distance()

		    INSN_180CFAE0D:
		    local16 += 1

		    [instruction error - managed method being called is null]

		    if (boolean2 != False)
                goto INSN_180CFAEE9
            endif
		    ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> outRegister = this.OutRegister

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		    System.Int32 local33 = outRegister.BlackboardIndex
		    System.Single single3 = float3.z

		    context.WriteToBlackboard<Unity.Mathematics.float3>()
		    ulong local35 = 0
		    return local35
		endif
        
		return 1


