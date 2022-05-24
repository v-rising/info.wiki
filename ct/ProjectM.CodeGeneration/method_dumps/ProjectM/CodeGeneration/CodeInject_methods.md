Type: CodeInject


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeInject
	System.Void .ctor(System.String id, System.String currentContents, System.String indentedContents, System.String currentFullContents, ProjectM.CodeGeneration.Indent indent)
		this.KeepHeaderAndFooter = True

		base..ctor()
		this.ID = id
		this.OriginalContents = currentContents
		this.OriginalIndentedContents = indentedContents
		this.OriginalFullContents = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeInject
	static ProjectM.CodeGeneration.CodeInject Find(System.String baseText, System.String id)
		ulong local2 = 0
		System.String headerTemplate = ProjectM.CodeGeneration.CodeInject.HeaderTemplate
		System.String footerTemplate = ProjectM.CodeGeneration.CodeInject.FooterTemplate

		System.Boolean boolean = ProjectM.CodeGeneration.CodeHelper.TryFindSection()

		if (boolean != False)
		    ProjectM.CodeGeneration.CodeInject codeInject = new ProjectM.CodeGeneration.CodeInject()
		    codeInject.KeepHeaderAndFooter = True

		    codeInject..ctor(local2) //(Indent indent)
		    codeInject.ID = id
		    codeInject.OriginalContents = local2
		    codeInject.OriginalIndentedContents = local2
		    codeInject.OriginalFullContents = local2
		    return codeInject
		endif
        
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeInject
	System.String ToString()
		ulong local1 = 0
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = this._Rows
		System.Int32 32 = 32

		while (local1 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Rows._items
		     local6 = _items[]

		    ProjectM.CodeGeneration.CodeHelper.Append()
		    System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows2 = this._Rows
		    local1 += 1
		     += 8
		endwhile
        

		if (this.KeepHeaderAndFooter != False)
            goto INSN_185E6EA2E
        endif
		return local2

		INSN_185E6EA2E:

		System.String string = .PadLeft()
		System.String headerTemplate = ProjectM.CodeGeneration.CodeInject.HeaderTemplate

		System.String string2 = headerTemplate.Replace()
		ulong local15 = 0

		System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		System.String footerTemplate = ProjectM.CodeGeneration.CodeInject.FooterTemplate

		System.String string4 = footerTemplate.Replace("{ID}", local15) //(String oldValue, String newValue)

		System.String string5 = System.String.Concat(string, string4) //(String str0, String str1)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(local2) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_185E6EC9E
        endif
		System.Int64 local24 = 5
		System.String[] local25 = new System.String[5]

		if (string3 == 0)
            goto INSN_185E6EB5B
        endif

		if (local25 == 0)
            goto INSN_185E6ECEF
        endif

		INSN_185E6EB5B:
		local25[0] = string3
		  = .

		if (string3 == 0)
            goto INSN_185E6EBC3
        endif

		if (constant63 == 0)
            goto INSN_185E6ED0F
        endif

		INSN_185E6EBC3:
		local25[1] = string3

		if (local2 == 0)
            goto INSN_185E6EBF9
        endif

		if (constant63 == 0)
            goto INSN_185E6ED2F
        endif

		INSN_185E6EBF9:
		local25[2] = local2
		  = .

		if (local2 == 0)
            goto INSN_185E6EC40
        endif

		if (CodeHelper == 0)
            goto INSN_185E6ED4F
        endif

		INSN_185E6EC40:
		local25[3] = local2

		if (string5 == 0)
            goto INSN_185E6EC76
        endif

		if (CodeHelper == 0)
            goto INSN_185E6ED6F
        endif

		INSN_185E6EC76:
		local25[4] = string5
		ulong local26 = 0

		System.String string6 = System.String.Concat(local25) //(String[] values)

		INSN_185E6EC9E:
		  = .

		System.String string7 = System.String.Concat(string3, local26, string5) //(String str0, String str1, String str2)
		throw new System.NullReferenceException()

		INSN_185E6ECEF:

		INSN_185E6ED0F:

		INSN_185E6ED2F:

		INSN_185E6ED4F:

		INSN_185E6ED6F:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeInject
	static System.Void .cctor()
		ProjectM.CodeGeneration.CodeInject.HeaderTemplate = "// #CodeGen Inject Start [{ID}]"
		 += 8
		ProjectM.CodeGeneration.CodeInject.HeaderTemplate = "// #CodeGen Inject End [{ID}]"


