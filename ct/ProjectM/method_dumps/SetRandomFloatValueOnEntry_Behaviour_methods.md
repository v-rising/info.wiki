Type: SetRandomFloatValueOnEntry_Behaviour


	Generated Pseudocode:

	Declaring Type: SetRandomFloatValueOnEntry_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Single single = this.Max
		System.Single single2 = this.Min
		System.String parameter = this.Parameter

		System.Single single3 = UnityEngine.Random.Range(single2, single) //(Single minInclusive, Single maxInclusive)

		animator.SetFloat(parameter, single3) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetRandomFloatValueOnEntry_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)



	Generated Pseudocode:

	Declaring Type: SetRandomFloatValueOnEntry_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)



	Generated Pseudocode:

	Declaring Type: SetRandomFloatValueOnEntry_Behaviour
	System.Void .ctor()
		this.Max = 1

		base..ctor()
		return


