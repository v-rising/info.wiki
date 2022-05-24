Type: MaterialTests


	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.MaterialTests
	static System.Void TestFadeOutSupport(UnityEngine.GameObject gameObject, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ulong local2 = 0

		UnityEngine.Renderer[] componentsInChildren = ProjectM.GetComponentUtility.GetComponentsInChildren<UnityEngine.Renderer>(gameObject) //(GameObject gameObject)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 length = componentsInChildren.Length

		if (local4 < length)
		    UnityEngine.Renderer renderer = componentsInChildren[local5]

		    UnityEngine.GameObject gameObject = renderer.gameObject

		    ProjectM.Presentation.NoFadeOutComponent componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.Presentation.NoFadeOutComponent>(gameObject) //(GameObject gameObject)
		    ulong local12 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInParent, local12) //(Object x, Object y)

		    if (boolean == False)

		        UnityEngine.Material sharedMaterial = renderer.GetSharedMaterial()

		        if (sharedMaterial != 0)

		            UnityEngine.Shader shader = sharedMaterial.shader
		        else
		            ulong local18 = 0
		        endif
                
		        ulong local20 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local18, local20) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_1825952F2
                endif
		        ulong local23 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(sharedMaterial, local23) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_1825952F2
                endif

		        System.Int32 int32 = local18.FindPropertyIndex("_DitherAlpha") //(String propertyName)

		        System.Boolean isKeywordEnabled = sharedMaterial.IsKeywordEnabled("_ALPHATEST_ON") //(String keyword)

		        if (isKeywordEnabled != False)
                    goto INSN_18259527E
                endif

		        if (local2 != 0)
                    goto INSN_182595248
                endif
		        System.Int32 12 = 12

		        ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(12, "Renderer doesn't support fading.", gameObject) //(IssueCategory category, String title, Object asset)

		        INSN_182595248:

		        System.String name = renderer.name

		        System.String string = System.String.Concat(name, " has a material that doesn't have alpha clipping enabled. Need it to support fading.") //(String str0, String str1)
		        ulong local36 = 0

		        ProjectM.ContentTesting.ContentIssue contentIssue2 = contentIssue.SubIssue(string, local36) //(String title, Object asset)

		        INSN_18259527E:

		        System.String name2 = local18.name

		        System.Boolean boolean4 = System.String.Equals(name2, "Shader Graphs/Shader_Fluff") //(String a, String b)

		        if (boolean4 == False)
                    goto INSN_1825952F2
                endif

		        if (contentIssue != 0)
                    goto INSN_1825952BB
                endif

		        ProjectM.ContentTesting.ContentIssue contentIssue3 = ProjectM.ContentTesting.ContentIssue.CreateError()

		        INSN_1825952BB:

		        System.String name3 = sharedMaterial.name

		        System.String string2 = System.String.Concat(name3, " uses the Shader_Fluff shader, which doesn't support fading.") //(String str0, String str1)
		        ulong local49 = 0

		        ProjectM.ContentTesting.ContentIssue contentIssue4 = contentIssue3.SubIssue(string2, local49) //(String title, Object asset)
		    endif
            
		    local5 += 1
		endif
        

		if (local2 == 0)
            goto INSN_182595317
        endif

		outIssues.Add(local2) //(T item)

		INSN_182595317:
		return
		throw new System.NullReferenceException()


