Type: SetMoveSpeedCustom


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedCustom
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Single single = context.ReadFromBlackboard<System.Single>()

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (single > 1000)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if ( != 0)
            goto INSN_180CFDE9E
        endif

		if (local6 <= single)
            goto INSN_180CFDEA1
        endif

		INSN_180CFDE9E:
		ulong local7 = 0

		INSN_180CFDEA1:

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(local7, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult


