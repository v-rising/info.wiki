Type: SetRandomValue_Behaviour


	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void OnStateMachineEnter(UnityEngine.Animator animator, System.Int32 stateMachinePathHash)
		System.Boolean local3 = this.Timing == 1

		this.SetRandomValue(local3, animator) //(Boolean canSetValue, Animator animator)
		return



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void OnStateMachineExit(UnityEngine.Animator animator, System.Int32 stateMachinePathHash)
		System.Boolean local3 = this.Timing == 4

		this.SetRandomValue(local3, animator) //(Boolean canSetValue, Animator animator)
		return



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Boolean local4 = this.Timing == 0

		this.SetRandomValue(local4, animator) //(Boolean canSetValue, Animator animator)
		return



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Boolean local4 = this.Timing == 2

		this.SetRandomValue(local4, animator) //(Boolean canSetValue, Animator animator)
		return



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.Boolean local4 = this.Timing == 3

		this.SetRandomValue(local4, animator) //(Boolean canSetValue, Animator animator)
		return



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void SetRandomValue(System.Boolean canSetValue, UnityEngine.Animator animator)

		if (canSetValue != False)
		    SetRandomValue_Behaviour/_ValueType valueType = this.ValueType

		    if (valueType == 0)
                goto INSN_1821326EF
            endif

		    if (valueType == 1)
                goto INSN_1821326BA
            endif

		    if (valueType == 2)
		        ulong local4 = 0

		        System.Single value = UnityEngine.Random.value

		        animator.SetBoolString()
		    endif
            
		endif
        
		return

		INSN_1821326BA:
		canSetValue += 1

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return

		INSN_1821326EF:
		System.Single single = this.Max
		System.Single single2 = this.Min

		System.Single single3 = UnityEngine.Random.Range(single2, single) //(Single minInclusive, Single maxInclusive)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SetRandomValue_Behaviour
	System.Void .ctor()
		this.Max = 1

		base..ctor()
		return


