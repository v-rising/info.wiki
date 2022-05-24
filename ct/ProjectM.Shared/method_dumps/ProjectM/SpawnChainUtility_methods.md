Type: SpawnChainUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainUtility
	static System.Double GetRemainingDuration(ProjectM.AutoChainInstanceData& instanceData, System.Double serverElapsedSeconds)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainUtility
	static System.Double GetTimePassed(ProjectM.AutoChainInstanceData& instanceData, ProjectM.AutoChainTransitionConstants constants, System.Double serverElapsedSeconds)
		System.Single transitionAfterDuration = constants.TransitionAfterDuration
		return transitionAfterDuration



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainUtility
	static ProjectM.AutoChainInstanceData CreateAutoChainData(System.Boolean usesAutoChain, ProjectM.AutoChainTransitionConstants autoChainConstants, System.Double serverElapsedSeconds, System.Double durationToPassForward)

		if (usesAutoChain != False)
		    System.Single transitionAfterDuration = autoChainConstants.TransitionAfterDuration

		    if (usesAutoChain > False)
		    endif
            
		    return transitionAfterDuration
		endif
        
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainUtility
	static System.Boolean TryCalculateDurationUntilMainElement(System.Int32 fromElementIndex, ProjectM.SpawnChainData/SpawnChainConstants chainConstants, System.Double& autoTransitionDurationToMainElement)
		ulong local4 = 0

		ProjectM.SpawnChainBlobAsset value = .Value

		ProjectM.SpawnChainBlobAsset value2 = .Value

		if (fromElementIndex == value2.MainElementIndex)
            goto INSN_1822BAE81
        endif

		ProjectM.SpawnChainBlobAsset value3 = .Value

		ProjectM.SpawnChainBlobAsset/ChainElement item = value3.Item

		if (item.UseAutoTransition != False)
		    System.Int32 chainElementTransitionIndex = item.AutoTransitionData.ChainElementTransitionIndex

		    ProjectM.SpawnChainBlobAsset/ChainElementTransition item2 = item.Item
		    local4 += 1
		endwhile
        
		goto INSN_1822BAE81
        
		ulong local13 = 0
		return local13

		INSN_1822BAE81:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainUtility
	static System.Double GetRandomInitialSpawnChainElementElapsed(Unity.Mathematics.Random& random, ProjectM.SpawnChainBlobAsset/ChainElement& spawnChainElement)

		if (spawnChainElement.UseAutoTransition != False)
		    System.Single transitionAfterDuration = spawnChainElement.AutoTransitionData.TransitionAfterDuration
		    ulong local3 = 0

		    if (local3 < transitionAfterDuration)
		        random.state = constant2
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5


