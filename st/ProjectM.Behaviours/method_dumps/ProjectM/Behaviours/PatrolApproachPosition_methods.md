Type: PatrolApproachPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPosition
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .

		T item2 = .Item
		  = .

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		[instruction error - managed method being called is null]

		T item3 = .Item
		  = .
		  = .
		  = .

		System.Single single2 = Unity.Mathematics.math.distance()
		ProjectM.Behaviours.PrivateField`1<System.Boolean> isStationary = this.IsStationary

		System.Boolean boolean = context.ReadFromBlackboard<System.Boolean>(isStationary) //(PrivateField`1 register)

		if (boolean == False)
		else

		    if (single2 > 0.30000001192092896)
		        ulong local17 = 0
		    endif
            
		    ProjectM.Behaviours.PrivateField`1<System.Boolean> isStationary2 = this.IsStationary

		    context.WriteToBlackboard<System.Boolean>(isStationary2, local17) //(PrivateField`1 register, T value)

		    if (local17 != 0)
                goto INSN_180CF624F
            endif

		    [instruction error - managed method being called is null]
		    System.Single local22 = single2 * 0.5

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_180CF60E6
            endif

		    if (single2 <= single2)
                goto INSN_180CF60E9
            endif

		    INSN_180CF60E6:

		    INSN_180CF60E9:

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_180CF60FD
            endif

		    if (local22 <= single2)
                goto INSN_180CF6101
            endif

		    INSN_180CF60FD:
		    single2 = local22

		    INSN_180CF6101:

		    ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(single2, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		    T item4 = .Item
		      = .

		    T item5 = .Item
		      = .
		      = .
		      = .
		      = .

		    .set_Item()

		    .set_Item()
		    return 2

		    INSN_180CF624F:
		    ulong local38 = 0

		    ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult2 = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(local38, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		    if ( == 0)
                goto INSN_180CF6112
            endif

		    [instruction error - managed method being called is null]

		    T item6 = .Item
		    System.Single local43 =  * 10
		    System.Single local44 =  * 10



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPosition
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPosition
	ProjectM.Behaviours.BehaviourTreeResult Exit(ProjectM.Behaviours.BehaviourTreeResult result, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local4 = result.value__

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPosition
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()
		return


