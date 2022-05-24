Type: PrintAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintAuthoring
	System.Void .ctor(Unity.Collections.FixedString64 message)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		  = message.
		this.Message = constant5
		System.Byte byte0014 = message.bytes.offset0016.byte0014
		this. = 
		System.Byte byte00142 = message.bytes.offset0032.byte0014
		this.Message.bytes.offset0016.byte0014 = byte0014
		this.Message.bytes.offset0032.byte0014 = byte00142
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		Unity.Collections.FixedString64 message = this.Message
		  = this.
		System.Byte byte0014 = this.Message.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Message.bytes.offset0032.byte0014

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Print>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 123


