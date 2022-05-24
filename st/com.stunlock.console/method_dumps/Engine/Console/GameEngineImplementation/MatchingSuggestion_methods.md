Type: MatchingSuggestion


	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	Engine.Console.ConsoleCommand get_BoundCommand()
		Engine.Console.IConsoleSuggestion suggestion = this.Suggestion
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2
		    local2 += 1
		endif
        

		Engine.Console.ConsoleCommand boundCommand = suggestion.BoundCommand
		return boundCommand
		 += IConsoleSuggestion
		boundCommand += constant5
		  = boundCommand.

		Engine.Console.ConsoleCommand boundCommand2 = suggestion.BoundCommand
		return boundCommand2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String get_SuggestionText()
		Engine.Console.IConsoleSuggestion suggestion = this.Suggestion
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String get_SuggestionTextLowerInvariant()
		Engine.Console.IConsoleSuggestion suggestion = this.Suggestion
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String get_SuggestionDescription()

		if (constant1 == 0)
		endif
        
		Engine.Console.IConsoleSuggestion suggestion = this.Suggestion
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.Int32 get_SuggestionStartOffset()
		System.Int32 _BaseTextSuggestionStartOffset = this._BaseTextSuggestionStartOffset
		return _BaseTextSuggestionStartOffset



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String get_ExtraSuggestionText()
		System.String _ExtraSuggestionText = this._ExtraSuggestionText
		return _ExtraSuggestionText



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.Boolean get_SuggestionStartMatches()
		System.Boolean _SuggestionStartMatches = this._SuggestionStartMatches
		return _SuggestionStartMatches



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.Void .ctor(System.String baseText, System.Int32 baseTextSuggestionStartOffset, Engine.Console.IConsoleSuggestion suggestion)

		base..ctor()
		this.Suggestion = suggestion
		this._BaseText = baseText
		this._BaseTextSuggestionStartOffset = baseTextSuggestionStartOffset

		System.String mergedBaseTextAndSuggestion = this.GetMergedBaseTextAndSuggestion(True, "", "") //(Boolean includeSuggestionStartOffset, String encloseSuggestionStart, String encloseSuggestionEnd)
		this.FullSuggestionText = mergedBaseTextAndSuggestion
		System.String fullSuggestionText = this.FullSuggestionText
		System.String _BaseText = this._BaseText

		System.Boolean boolean = fullSuggestionText.StartsWith(_BaseText) //(String value)
		this._SuggestionStartMatches = boolean

		if (boolean != False)
		    System.String fullSuggestionText2 = this.FullSuggestionText
		    System.String _BaseText2 = this._BaseText
		    System.Int32 m_stringLength = _BaseText2.m_stringLength

		    if (fullSuggestionText2.m_stringLength > m_stringLength)

		        System.String string = fullSuggestionText2.Substring(m_stringLength) //(Int32 startIndex)
		        this._ExtraSuggestionText = string
		    endif
            
		    this._ExtraSuggestionText = ""
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String GetBaseTextUntilSuggestionStart()
		System.String _BaseText = this._BaseText
		System.Int32 _BaseTextSuggestionStartOffset = this._BaseTextSuggestionStartOffset
		ulong local4 = 0

		System.String string = _BaseText.Substring(local4, _BaseTextSuggestionStartOffset) //(Int32 startIndex, Int32 length)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String GetBaseTextAfterSuggestionStart()
		System.String _BaseText = this._BaseText
		System.Int32 _BaseTextSuggestionStartOffset = this._BaseTextSuggestionStartOffset

		System.String string = _BaseText.Substring(_BaseTextSuggestionStartOffset) //(Int32 startIndex)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.MatchingSuggestion
	System.String GetMergedBaseTextAndSuggestion(System.Boolean includeSuggestionStartOffset, System.String encloseSuggestionStart, System.String encloseSuggestionEnd)

		if (includeSuggestionStartOffset != False)
		    System.String _BaseText = this._BaseText
		    System.Int32 _BaseTextSuggestionStartOffset = this._BaseTextSuggestionStartOffset
		    ulong local7 = 0

		    System.String string = _BaseText.Substring(local7, _BaseTextSuggestionStartOffset) //(Int32 startIndex, Int32 length)

		    System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		endif
        
		System.String _BaseText2 = this._BaseText
		System.Int32 _BaseTextSuggestionStartOffset2 = this._BaseTextSuggestionStartOffset

		System.String string3 = _BaseText2.Substring(_BaseTextSuggestionStartOffset2) //(Int32 startIndex)

		System.String string4 = string3.ToLowerInvariant()
		Engine.Console.IConsoleSuggestion suggestion = this.Suggestion

		if (string4 != 0)
            goto INSN_183DE5A31
        endif

		INSN_183DE5A31:
		Engine.Console.IConsoleSuggestion suggestion2 = this.Suggestion

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183DE5C50
        endif

		System.String string5 = string4.ToLowerInvariant()

		System.Boolean boolean = string5.Contains(string4) //(String value)

		if (boolean == False)
            goto INSN_183DE5C50
        endif

		System.String string6 = string4.ToLowerInvariant()

		System.Int32 int32 = string6.IndexOf(string4) //(String value)
		System.Int64 local30 = 5
		System.String[] local31 = new System.String[5]

		if ("" == 0)
            goto INSN_183DE5AFD
        endif

		if (local31 == 0)
            goto INSN_183DE5C8C
        endif

		INSN_183DE5AFD:
		local31[0] = ""

		if (encloseSuggestionStart == 0)
            goto INSN_183DE5B33
        endif

		if (local31 == 0)
            goto INSN_183DE5C9C
        endif

		INSN_183DE5B33:
		local31[1] = encloseSuggestionStart
		ulong local33 = 0

		System.String string7 = string4.Substring(local33, int32) //(Int32 startIndex, Int32 length)

		if (string7 == 0)
            goto INSN_183DE5B7C
        endif

		if (string7 == 0)
            goto INSN_183DE5CAC
        endif

		INSN_183DE5B7C:
		local31[2] = string7

		if (encloseSuggestionEnd == 0)
            goto INSN_183DE5BB2
        endif

		if (string7 == 0)
            goto INSN_183DE5CBC
        endif

		INSN_183DE5BB2:
		local31[3] = encloseSuggestionEnd
		System.Int32 m_stringLength = string4.m_stringLength

		System.String string8 = string4.Substring(int32, m_stringLength) //(Int32 startIndex, Int32 length)

		if (string8 == 0)
            goto INSN_183DE5C06
        endif

		if (string8 == 0)
            goto INSN_183DE5CCC
        endif

		INSN_183DE5C06:
		local31[4] = string8

		System.String string9 = System.String.Concat(local31) //(String[] values)
		System.Int32 m_stringLength2 = string4.m_stringLength
		m_stringLength2 += int32
		ulong local42 = 0

		System.String string10 = string4.Remove(local42, m_stringLength2) //(Int32 startIndex, Int32 count)

		INSN_183DE5C50:

		System.String string11 = System.String.Concat(string9, encloseSuggestionStart, string10, encloseSuggestionEnd) //(String str0, String str1, String str2, String str3)
		return string11
		throw new System.NullReferenceException()

		INSN_183DE5C8C:

		INSN_183DE5C9C:

		INSN_183DE5CAC:

		INSN_183DE5CBC:

		INSN_183DE5CCC:


