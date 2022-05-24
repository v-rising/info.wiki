Type: SetFloatParameterDuringState_Behaviour


	Generated Pseudocode:

	Declaring Type: SetFloatParameterDuringState_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)



	Generated Pseudocode:

	Declaring Type: SetFloatParameterDuringState_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Single valueInState = this.ValueInState
		System.String parameter = this.Parameter

		animator.SetFloat(parameter, valueInState) //(String name, Single value)
		System.String optionalSourceParameter = this.OptionalSourceParameter

		if (optionalSourceParameter != 0)

		    if (optionalSourceParameter.m_stringLength > 0)
		        System.String parameter2 = this.Parameter

		        System.Single float = animator.GetFloat(optionalSourceParameter) //(String name)
		        valueInState = float

		        animator.SetFloat(parameter2, valueInState) //(String name, Single value)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetFloatParameterDuringState_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)

		if (this.DontNeutralize == False)
		    System.Single defaultValue = this.DefaultValue
		    System.String parameter = this.Parameter

		    animator.SetFloat(parameter, defaultValue) //(String name, Single value)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetFloatParameterDuringState_Behaviour
	System.Void .ctor()

		base..ctor()
		return


