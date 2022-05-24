Type: ComponentInformation


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation
	System.String GetName()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)

		System.Boolean boolean = System.String.op_Inequality()

		if (boolean != False)

		    System.String string = System.String.Format("Components has mismatching ComponentNames. C1: '{0}', C2: '{1}'", boolean, boolean) //(String format, Object arg0, Object arg1)
		    System.Int32 2 = 2

		    checker.CompatibilityIssue(2, string) //(PersistenceIssueType persistenceIssueType, String issue)
		endif
        

		if (this.Persistent == False)
            goto INSN_182029A88
        endif

		if (this.StableTypeHash != boolean)
            goto INSN_182029A9D
        endif

		if (this.ComponentSize == constant22)
            goto INSN_182029A88
        endif

		System.String string2 = System.String.Format()
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, string2) //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_182029A88:
		return

		INSN_182029A9D:

		System.String string3 = System.String.Format("Components has mismatching StableTypeHashes. C1: '{0}', C2: '{1}'", string2, string2) //(String format, Object arg0, Object arg1)

		if (constant33 != 0)
            goto INSN_182029A76
        endif
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation
	System.String ToString()
		System.UInt64 stableTypeHash = this.StableTypeHash
		System.Int32 componentSize = this.ComponentSize

		System.String string = System.String.Format()
		return string


