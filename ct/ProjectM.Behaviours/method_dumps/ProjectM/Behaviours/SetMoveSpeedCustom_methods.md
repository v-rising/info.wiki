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
            goto INSN_18246BABE
        endif

		if (local6 <= single)
            goto INSN_18246BAC1
        endif

		INSN_18246BABE:
		ulong local7 = 0

		INSN_18246BAC1:

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(local7, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult


