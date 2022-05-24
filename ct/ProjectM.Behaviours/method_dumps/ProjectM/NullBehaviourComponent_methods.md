Type: NullBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.NullBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring != 0)

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_18246338A
            endif
		endif
        
		local2[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return selectorAuthoring
		throw new System.NullReferenceException()

		INSN_18246338A:



	Generated Pseudocode:

	Declaring Type: ProjectM.NullBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 0

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		    succeedAuthoring..ctor()

		    if (succeedAuthoring != 0)

		        if (succeedAuthoring == 0)
                    goto INSN_1824635AF
                endif
		    endif
            
		    local5[0] = succeedAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_1824635CF
            endif
		    local1[1] = repeaterAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_1824635AF:

		INSN_1824635CF:



	Generated Pseudocode:

	Declaring Type: ProjectM.NullBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.NullBehaviourComponent
	System.Void .ctor()

		base..ctor()
		return


