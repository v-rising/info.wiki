Type: SetBoolParameterDuringState_Behaviour


	Generated Pseudocode:

	Declaring Type: ProjectM.SetBoolParameterDuringState_Behaviour
	System.Void OnStateEnter(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)

		System.Single normalizedTime = stateInfo.normalizedTime

		System.Single layerWeight = animator.GetLayerWeight(layerIndex) //(Int32 layerIndex)

		if (layerWeight != this.LayerWeightMinThreshold)

		    if (layerWeight != this.LayerWeightMinThreshold)

		        System.Single normalizedTime2 = stateInfo.normalizedTime
		        System.Single normalizedTimeOfExit = this.NormalizedTimeOfExit
		    endif
            
		    System.Boolean trueInState = this.TrueInState
		    System.String parameter = this.Parameter

		    animator.SetBool(parameter, trueInState) //(String name, Boolean value)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetBoolParameterDuringState_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)

		System.Single layerWeight = animator.GetLayerWeight(layerIndex) //(Int32 layerIndex)
		ulong local6 = 0

		if (layerWeight > local6)

		    System.Single normalizedTime = stateInfo.normalizedTime

		    if (normalizedTime < this.NormalizedTimeOfEntry)

		        if (this.NegativeUntilEntry != False)
		            System.Boolean local9 = this.TrueInState == False
		        else

		            if (layerWeight > this.LayerWeightMinThreshold)

		                if (layerWeight != this.LayerWeightMinThreshold)

		                    if (layerWeight != this.LayerWeightMinThreshold)

		                        System.Single normalizedTime2 = stateInfo.normalizedTime
		                        System.Single normalizedTimeOfExit = this.NormalizedTimeOfExit
		                    endif
                            
		                    System.Boolean trueInState = this.TrueInState
		                endif
                        
		                System.String parameter = this.Parameter

		                animator.SetBool(parameter, trueInState) //(String name, Boolean value)
		            endif
                    

		            if (this.DontNeutralize != False)
                        goto INSN_18212E776
                    endif

		            if (this._HasNeutralized != False)
                        goto INSN_18212E776
                    endif
		            System.Single layerWeightMinThreshold = this.LayerWeightMinThreshold

		            if (layerWeightMinThreshold >= layerWeight)
                        goto INSN_18212E75B
                    endif

		            if (layerWeightMinThreshold == layerWeight)
                        goto INSN_18212E776
                    endif

		            System.Single normalizedTime3 = stateInfo.normalizedTime

		            if (normalizedTime3 <= this.NormalizedTimeOfExit)
                        goto INSN_18212E776
                    endif

		            INSN_18212E75B:
		            System.String parameter2 = this.Parameter
		            System.Boolean local22 = this.TrueInState == False

		            animator.SetBool(parameter2, local22) //(String name, Boolean value)
		            this._HasNeutralized = True

		            INSN_18212E776:
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetBoolParameterDuringState_Behaviour
	System.Void OnStateExit(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)

		if (this.DontNeutralize == False)
		    System.String parameter = this.Parameter
		    System.Boolean local5 = this.TrueInState == False

		    animator.SetBool(parameter, local5) //(String name, Boolean value)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetBoolParameterDuringState_Behaviour
	System.Void .ctor()

		base..ctor()
		return


