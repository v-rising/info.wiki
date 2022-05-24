Type: ReferencedAssetResult


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetResult
	System.Void .ctor(System.Boolean trackIssues, System.Boolean trackReferences, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> customIssuesList, System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> customReferencedAssetsList)

		base..ctor()

		if (trackIssues != False)

		    if (customIssuesList == 0)
		        System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		        list..ctor()
		    endif
            
		    this.Issues = customIssuesList
		endif
        

		if (trackReferences == False)
            goto INSN_181211C18
        endif

		if (constant14 != 0)
            goto INSN_181211C04
        endif
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> list2 = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>()

		list2..ctor()

		INSN_181211C04:
		this.ReferencedAssets = list2

		INSN_181211C18:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetResult
	System.Void ResetLists()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> issues = this.Issues

		if (issues != 0)

		    issues.Clear()
		endif
        
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = this.ReferencedAssets

		if (referencedAssets == 0)
            goto INSN_181211B20
        endif

		referencedAssets.Clear()
		return

		INSN_181211B20:
		return


