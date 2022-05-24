Type: NewsData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsData
	System.String get_Hash()
		System.String _Hash = this._Hash
		return _Hash



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsData
	System.Void Process(System.String rawData)
		ulong local3 = 0
		ulong local4 = 0

		System.String string = ProjectM.UI.NewsPanelEntry.ComputeSha256Hash(rawData) //(String rawString)
		this._Hash = string
		System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list = this.Ads

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.

		    System.String string2 = ProjectM.UI.NewsPanelEntry.ComputeSha256Hash("https://") //(String rawString)
		    System.Int32 64 = 64
		      = local3.

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
		        ulong local14 = 0
		        local3. = local14
		    endif
            
		      = local3.

		    System.Boolean boolean2 = .StartsWith("https://") //(String value)
		    local3. = boolean2
		endif
        
		local4 += 1

		.Dispose()

		if (constant24 != 0)
            goto INSN_18082E82A
        endif

		if (local4 == 0)
            goto INSN_18082E71A
        endif
		System.Int32 -1 = 4294967295

		INSN_18082E71A:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18082E7DF
        endif
		  = local3.

		System.String string3 = ProjectM.UI.NewsPanelEntry.ComputeSha256Hash("https://") //(String rawString)
		System.Int32 64 = 64
		  = local3.

		[instruction error - managed method being called is null]

		if (string3 == 0)
            goto INSN_18082E7BF
        endif
		ulong local24 = 0
		local3. = local24

		INSN_18082E7BF:
		  = local3.

		System.Boolean boolean4 = .StartsWith("https://") //(String value)
		local3. = boolean4

		INSN_18082E7DF:

		.Dispose()

		if (constant46 != 0)
            goto INSN_18082E840
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18082E82A:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18082E840:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsData
	System.Void .ctor()

		base..ctor()
		return


