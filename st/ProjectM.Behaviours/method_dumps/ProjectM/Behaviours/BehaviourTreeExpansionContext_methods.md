Type: BehaviourTreeExpansionContext


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> GetBlackboardBuffer()
		this.JobIndex = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void .ctor(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardBuffer, Unity.Entities.Entity subject, ProjectM.Behaviours.BehaviourTreeInstance treeInstance, Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> runningNodesForSubject, System.Int32 jobIndex)
		this._BlackboardBuffer = constant4

		..ctor()
		this._Blackboard = local7
		this.JobIndex = 0
		this.Subject = subject
		this.TreeInstance = treeInstance
		ulong local9 = 0
		this.RunningNodesForSubject = constant4
		System.Int32 8 = 8
		System.Int32 2 = 2

		..ctor(8, 2) //(Int32 capacity, Allocator allocator)
		this.AbortedNodes = local9
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void SetAborted(System.UInt16 nodeIndex)

		System.Boolean boolean = .Add(nodeIndex) //(T item)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Boolean IsAborted(System.UInt16 nodeIndex)

		System.Boolean boolean = .Contains(nodeIndex) //(T item)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void WriteToBlackboard(System.Int32 registerIndex, T value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	T ReadFromBlackboard(System.Int32 registerIndex)
		Stunlock.Sequencer.Blackboard _Blackboard = this._Blackboard

		System.String playerId = _Blackboard.PlayerId
		return playerId



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void WriteToBlackboard(ProjectM.Behaviours.PrivateField`1<T> register, T value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void WriteToBlackboard(ProjectM.Behaviours.SharedField`1<T> register, T value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	System.Void WriteToBlackboard(ProjectM.Behaviours.OptionalSharedField`1<T> register, T value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	T ReadFromBlackboard(ProjectM.Behaviours.PrivateField`1<T> register)
		Stunlock.Sequencer.Blackboard _Blackboard = this._Blackboard

		System.String playerId = _Blackboard.PlayerId
		return playerId



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	T ReadFromBlackboard(ProjectM.Behaviours.SharedField`1<T> register)
		Stunlock.Sequencer.Blackboard _Blackboard = this._Blackboard

		System.String playerId = _Blackboard.PlayerId
		return playerId



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
	T ReadFromBlackboard(ProjectM.Behaviours.OptionalSharedField`1<T> register)
		Stunlock.Sequencer.Blackboard _Blackboard = this._Blackboard

		System.String playerId = _Blackboard.PlayerId
		return playerId


