Type: SpawnChainAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAsset
	ProjectM.ContentTesting.TestGroupFlags ProjectM.ContentTesting.IScriptableObjectContentTest.get_TestGroups()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAsset
	System.Void ProjectM.ContentTesting.IScriptableObjectContentTest.Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.ScriptableObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ProjectM.SpawnChainAssetElement mainElement = this.MainElement
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(mainElement, local5) //(Object x, Object y)

		if (boolean != False)
		    System.Int32 10 = 10

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(10, "MainElement is not set.", this) //(IssueCategory category, String title, Object asset)

		    outIssues.Add(contentIssue) //(T item)
		endif
        
		ulong local10 = 0
		System.Int32 1 = 1
		ProjectM.SpawnChainAssetElement[] chain = this.Chain

		if (chain == 0)
            goto INSN_180BD4204
        endif
		System.Int32 length = chain.Length

		INSN_180BD4204:
		ulong local13 = 0

		if (local10 >= local13)
            goto INSN_180BD465C
        endif
		ProjectM.SpawnChainAssetElement spawnChainAssetElement = chain[local10]
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(spawnChainAssetElement, local16) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_180BD45EE
        endif
		ProjectM.SpawnChainAssetElement mainElement2 = this.MainElement

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(mainElement2, spawnChainAssetElement) //(Object x, Object y)
		System.String elementId = spawnChainAssetElement.ElementId

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_180BD430C
        endif

		System.String string = System.String.Format("Chain Element[{0}] has null ElementId.", local24) //(String format, Object arg0)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue2 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string, this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue2) //(T item)

		INSN_180BD430C:
		ulong local29 = 0
		ProjectM.SpawnChainAssetElement/ElementTransition[] transitions = spawnChainAssetElement.Transitions

		if (transitions == 0)
            goto INSN_180BD431E
        endif
		System.Int32 length2 = transitions.Length

		INSN_180BD431E:
		ulong local32 = 0

		if (local29 >= local32)
            goto INSN_180BD464B
        endif
		ProjectM.SpawnChainAssetElement/ElementTransition elementTransition = transitions[local29]

		if (elementTransition == 0)
            goto INSN_180BD458D
        endif
		ProjectM.SpawnChainTransitionId transitionId = elementTransition.TransitionId
		ulong local36 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(transitionId, local36) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_180BD43F1
        endif

		System.String string2 = System.String.Format("Chain Element[{0}] has a Transition[{1}] with a null TransitionId. Please bind it.", local38, local39) //(String format, Object arg0, Object arg1)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue3 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string2, this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue3) //(T item)

		INSN_180BD43F1:
		ProjectM.SpawnChainAssetElement elementToSpawnOnTransition = elementTransition.ElementToSpawnOnTransition
		ulong local46 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(elementToSpawnOnTransition, local46) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_180BD4514
        endif
		ulong local48 = 0
		ProjectM.SpawnChainAssetElement[] chain2 = this.Chain

		if (chain2 == 0)
            goto INSN_180BD443E
        endif
		System.Int32 length3 = chain2.Length

		INSN_180BD443E:
		ulong local51 = 0

		if (local48 >= local51)
            goto INSN_180BD4496
        endif
		ProjectM.SpawnChainAssetElement elementToSpawnOnTransition2 = elementTransition.ElementToSpawnOnTransition
		ProjectM.SpawnChainAssetElement spawnChainAssetElement2 = chain2[local48]

		System.Boolean boolean6 = UnityEngine.Object.op_Equality(spawnChainAssetElement2, elementToSpawnOnTransition2) //(Object x, Object y)

		if (boolean6 != False)
            goto INSN_180BD4507
        endif
		local48 += 1

		INSN_180BD4496:

		System.String string3 = System.String.Format("Chain Element[{0}] has a Transition[{1}] with ElementToSpawnOnTransition that points at an element that doesn't exist in the chain.", local56, local57) //(String format, Object arg0, Object arg1)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue4 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string3, this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue4) //(T item)

		INSN_180BD4507:
		local29 += 1

		INSN_180BD4514:

		System.String string4 = System.String.Format("Chain Element[{0}] has a Transition[{1}] with ElementToSpawnOnTransition == null.", local62, local63) //(String format, Object arg0, Object arg1)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue5 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string4, this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue5) //(T item)
		local29 += 1

		INSN_180BD458D:

		System.String string5 = System.String.Format("Chain Element[{0}] has a Transition[{1}] that is null.", local68, local69) //(String format, Object arg0, Object arg1)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue6 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string5, this) //(IssueCategory category, String title, Object asset)

		INSN_180BD45EE:

		System.String string6 = System.String.Format("Chain Element[{0}] is null.", local74) //(String format, Object arg0)
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue7 = ProjectM.ContentTesting.ContentIssue.CreateError(10, string6, this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue7) //(T item)
		local10 += 1

		INSN_180BD464B:
		local10 += 1

		INSN_180BD465C:

		if (local21 != 0)
            goto INSN_180BD468E
        endif
		System.Int32 10 = 10

		ProjectM.ContentTesting.ContentIssue contentIssue8 = ProjectM.ContentTesting.ContentIssue.CreateError(10, "Configured MainElement does not exist among Chain elements.", this) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue8) //(T item)

		INSN_180BD468E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainAsset
	System.Void .ctor()

		base..ctor()
		return


