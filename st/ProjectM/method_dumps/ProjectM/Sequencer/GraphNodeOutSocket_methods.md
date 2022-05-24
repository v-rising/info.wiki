Type: GraphNodeOutSocket


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	System.Void SetGuidOverride(System.String guid)
		this._Guid = guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	Stunlock.Sequencer.BlackboardRegisterType get_SocketType()
		Stunlock.Sequencer.BlackboardRegisterType _SocketType = this._SocketType
		return _SocketType



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	System.Void set_SocketType(Stunlock.Sequencer.BlackboardRegisterType value)
		this._SocketType = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	ProjectM.Sequencer.SequenceGraphNode get_Node()
		ProjectM.Sequencer.SequenceGraphNode _Node = this._Node
		return _Node



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeOutSocket
	System.Void .ctor(ProjectM.Sequencer.SequenceGraphNode node)
		ulong local2 = 0

		base..ctor()

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this._Guid = string
		this._Node = node
		this._SocketType = 0
		return


