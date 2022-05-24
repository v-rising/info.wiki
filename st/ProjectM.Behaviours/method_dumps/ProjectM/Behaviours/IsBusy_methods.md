Type: IsBusy


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBusy
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean isCasting = .IsCasting()

		    if (isCasting != False)
                goto INSN_180CEC8CA
            endif
		endif
        
		Unity.Entities.Entity subject2 = context.Subject

		System.Boolean boolean2 = .HasComponent(subject2) //(Entity entity)

		if (boolean2 == False)
            goto INSN_180CEC8CE
        endif
		Unity.Entities.Entity subject3 = context.Subject

		ProjectM.IsSpellControlled item2 = .Item
		ProjectM.ModifiableBool local15 = item2.Value

		System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(local15) //(ModifiableBool e)

		if (boolean3 == False)
            goto INSN_180CEC8CE
        endif

		INSN_180CEC8CA:

		INSN_180CEC8CE:
		ulong local17 = 0
		return local17


