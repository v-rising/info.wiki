Type: SequenceEditorNode_Comment


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.String get_CommentText()
		System.String _CommentText = this._CommentText
		return _CommentText



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.Void set_CommentText(System.String value)
		this._CommentText = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.String get_ExtendedName()
		System.String _CommentText = this._CommentText

		if (_CommentText != 0)

		    System.String string = _CommentText.Trim()

		    if (string.m_stringLength > 2)
		        System.String _CommentText2 = this._CommentText
		        System.Char[] local5 = new System.Char[2]
		        local5[0] = 13
		        local5[0] = 10

		        System.String[] stringArray = _CommentText2.Split(local5) //(Char[] separator)

		        System.String string2 = System.Linq.Enumerable.FirstOrDefault<System.String>(stringArray) //(IEnumerable`1 source)

		        if (string2.m_stringLength <= 35)
                    goto INSN_18365A52A
                endif
		        ulong local10 = 0
		        System.Int32 35 = 35

		        System.String string3 = string2.Substring(local10, 35) //(Int32 startIndex, Int32 length)

		        System.String string4 = System.String.Concat(string3, "…") //(String str0, String str1)
		        return string4
		    endif
            
		    System.String _Name = this._Name

		    INSN_18365A52A:
		    return _Name
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.String get_IconClass()
		return "node-comment-icon"



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.Single GetDuration()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode_Comment
	System.Void .ctor()
		this._ExposeIdentifier = ""

		base..ctor()
		return


