Type: GraphSocketConnection


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.String get_NodeGuid()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.String get_SocketGuid()
		System.String _SocketGuid = this._SocketGuid
		return _SocketGuid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.Void .ctor(System.String nodeGuid, System.String socketGuid)
		this._NodeGuid = nodeGuid
		this._SocketGuid = socketGuid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.Boolean get_IsEmpty()

		[instruction error - managed method being called is null]

		if ( != 0)
		    return True
		endif
        
		System.String _SocketGuid = this._SocketGuid

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_SocketGuid) //(String value)
		return isNullOrEmpty



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	static ProjectM.Sequencer.GraphSocketConnection get_Empty()
		il2cppMethodInfo. = 0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.Boolean Is(System.String nodeGuid, System.String socketGuid)

		[instruction error - managed method being called is null]

		if ( == 0)
		    return 
		endif
        
		System.String _SocketGuid = this._SocketGuid

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.Boolean SocketIs(System.String socketGuid)
		System.String _SocketGuid = this._SocketGuid

		System.Boolean boolean = System.String.Equals(_SocketGuid, socketGuid) //(String a, String b)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphSocketConnection
	System.String ToString()
		System.String[] local1 = new System.String[5]

		if ("(NodeGuid: " != 0)

		    if ("(NodeGuid: " == 0)
                goto INSN_18487063D
            endif
		endif
        
		local1[0] = "(NodeGuid: "

		if (constant17 == 0)
            goto INSN_184870543
        endif

		if ("(NodeGuid: " == 0)
            goto INSN_18487065D
        endif

		INSN_184870543:
		local1[1] = constant17

		if (", SocketGuid: " == 0)
            goto INSN_184870587
        endif

		if (", SocketGuid: " == 0)
            goto INSN_18487067D
        endif

		INSN_184870587:
		local1[2] = ", SocketGuid: "
		System.String _SocketGuid = this._SocketGuid

		if (_SocketGuid == 0)
            goto INSN_1848705C1
        endif

		if (", SocketGuid: " == 0)
            goto INSN_18487069D
        endif

		INSN_1848705C1:
		local1[3] = _SocketGuid

		if (")" == 0)
            goto INSN_184870605
        endif

		if (")" == 0)
            goto INSN_1848706BD
        endif

		INSN_184870605:
		local1[4] = ")"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_18487063D:

		INSN_18487065D:

		INSN_18487067D:

		INSN_18487069D:

		INSN_1848706BD:


