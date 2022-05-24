Type: SetStanceInt_Behaviour


	Generated Pseudocode:

	Declaring Type: SetStanceInt_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)



	Generated Pseudocode:

	Declaring Type: SetStanceInt_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Int32 valueInState = this.ValueInState
		System.String parameter = this.Parameter

		animator.SetInteger(parameter, valueInState) //(String name, Int32 value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetStanceInt_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)

		if (this.DontNeutralize == False)
		    System.Int32 defaultValue = this.DefaultValue
		    System.String parameter = this.Parameter

		    animator.SetInteger(parameter, defaultValue) //(String name, Int32 value)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetStanceInt_Behaviour
	System.Void .ctor()

		base..ctor()
		return


