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
                goto INSN_181F9C2DD
            endif
		endif
        
		local1[0] = "(NodeGuid: "

		if (constant17 == 0)
            goto INSN_181F9C1E3
        endif

		if ("(NodeGuid: " == 0)
            goto INSN_181F9C2FD
        endif

		INSN_181F9C1E3:
		local1[1] = constant17

		if (", SocketGuid: " == 0)
            goto INSN_181F9C227
        endif

		if (", SocketGuid: " == 0)
            goto INSN_181F9C31D
        endif

		INSN_181F9C227:
		local1[2] = ", SocketGuid: "
		System.String _SocketGuid = this._SocketGuid

		if (_SocketGuid == 0)
            goto INSN_181F9C261
        endif

		if (", SocketGuid: " == 0)
            goto INSN_181F9C33D
        endif

		INSN_181F9C261:
		local1[3] = _SocketGuid

		if (")" == 0)
            goto INSN_181F9C2A5
        endif

		if (")" == 0)
            goto INSN_181F9C35D
        endif

		INSN_181F9C2A5:
		local1[4] = ")"

		System.String string = System.String.Concat(local1) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181F9C2DD:

		INSN_181F9C2FD:

		INSN_181F9C31D:

		INSN_181F9C33D:

		INSN_181F9C35D:


