Type: GraphNodeMenuPathAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeMenuPathAttribute
	System.String get_Path()
		System.String _Path = this._Path
		return _Path



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.GraphNodeMenuPathAttribute
	System.Void .ctor(System.String path)

		base..ctor()

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(path) //(String value)

		if (isNullOrWhiteSpace != False)
		    System.String empty = System.String.Empty
		endif
        
		this._Path = path
		System.String _Path = this._Path

		[instruction error - managed method being called is null]

		if (isNullOrWhiteSpace != False)
            goto INSN_181F9BFE4
        endif
		System.String _Path2 = this._Path

		System.Boolean boolean = _Path2.EndsWith("/") //(String value)

		if (boolean != False)
            goto INSN_181F9BFE4
        endif
		System.String _Path3 = this._Path

		System.String string = System.String.Concat(_Path3, "/") //(String str0, String str1)
		this._Path = string

		INSN_181F9BFE4:
		return
		throw new System.NullReferenceException()


