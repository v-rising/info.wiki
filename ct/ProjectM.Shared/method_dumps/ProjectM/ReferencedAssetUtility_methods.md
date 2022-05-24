Type: ReferencedAssetUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static ProjectM.ReferencedAssetResult AnalyzeGameObject(UnityEngine.Object rootAsset, UnityEngine.GameObject gameObjectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig)
		ProjectM.ReferencedAssetResult referencedAssetResult = new ProjectM.ReferencedAssetResult()

		referencedAssetResult..ctor()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		list..ctor()
		referencedAssetResult.Issues = list
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> list2 = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>()

		list2..ctor()
		referencedAssetResult.ReferencedAssets = list2

		ProjectM.ReferencedAssetUtility.AnalyzeGameObject(rootAsset, gameObjectToTest, testConfig, referencedAssetResult) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		return referencedAssetResult
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static ProjectM.ReferencedAssetResult AnalyzeNonGameObject(UnityEngine.Object rootAsset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig)
		ProjectM.ReferencedAssetResult referencedAssetResult = new ProjectM.ReferencedAssetResult()

		referencedAssetResult..ctor()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		list..ctor()
		referencedAssetResult.Issues = list
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> list2 = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>()

		list2..ctor()
		referencedAssetResult.ReferencedAssets = list2

		ProjectM.ReferencedAssetUtility.AnalyzeNonGameObject(rootAsset, objectToTest, testConfig, referencedAssetResult) //(Object rootAsset, Object objectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		return referencedAssetResult
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static ProjectM.ReferencedAssetResult AnalyzeObject(UnityEngine.Object rootAsset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig)
		ProjectM.ReferencedAssetResult referencedAssetResult = new ProjectM.ReferencedAssetResult()

		referencedAssetResult..ctor()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		list..ctor()
		referencedAssetResult.Issues = list
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> list2 = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency>()

		list2..ctor()
		referencedAssetResult.ReferencedAssets = list2
		ulong local7 = 0

		if (objectToTest != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (objectToTest == 0)

		        if (objectToTest == 0)
                    goto INSN_182BDC287
                endif

		        ProjectM.ReferencedAssetUtility.AnalyzeGameObject()
		    else

		        UnityEngine.GameObject gameObject = objectToTest.gameObject

		        ProjectM.ReferencedAssetUtility.AnalyzeGameObject(rootAsset, gameObject, testConfig, referencedAssetResult) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		    else

		        ProjectM.ReferencedAssetUtility.AnalyzeNonGameObject(rootAsset, objectToTest, testConfig, referencedAssetResult) //(Object rootAsset, Object objectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		    endif
            
		    return referencedAssetResult
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static System.Void AnalyzeGameObject(UnityEngine.Object rootAsset, UnityEngine.GameObject gameObjectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetResult out_Result)
		ProjectM.ReferencedAssetInternal/ReferenceTester referenceTester = new ProjectM.ReferencedAssetInternal/ReferenceTester()

		referenceTester..ctor()
		. = referenceTester
		  = .

		.AnalyzeGameObject(rootAsset, gameObjectToTest, testConfig, out_Result) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static System.Void AnalyzeNonGameObject(UnityEngine.Object rootAsset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetResult out_Result)

		if (rootAsset != 0)

		    if (rootAsset != 0)
                goto INSN_182BDBF0E
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == Component)
		    else
		        ulong local5 = 0
		    endif
            

		    if (rootAsset != 0)
                goto INSN_182BDBF0E
            endif
		endif
        
		ProjectM.ReferencedAssetInternal/ReferenceTester referenceTester = new ProjectM.ReferencedAssetInternal/ReferenceTester()

		referenceTester..ctor()
		. = referenceTester
		  = .

		.AnalyzeObject(rootAsset, objectToTest, testConfig, out_Result) //(Object asset, Object objectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		return
		throw new System.NullReferenceException()

		INSN_182BDBF0E:
		throw new System.NullReferenceException()

		System.String name = .name

		System.String string = System.String.Concat("RootAsset ", name, " is of either GameObject or Component type. Use the appropriate overload") //(String str0, String str1, String str2)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetUtility
	static System.Void AnalyzeObject(UnityEngine.Object rootAsset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetResult out_Result)

		if (objectToTest != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (objectToTest == 0)

		        if (objectToTest == 0)
                    goto INSN_182BDC3AA
                endif

		        ProjectM.ReferencedAssetUtility.AnalyzeGameObject()
		    else

		        UnityEngine.GameObject gameObject = objectToTest.gameObject

		        ProjectM.ReferencedAssetUtility.AnalyzeGameObject(rootAsset, gameObject, testConfig, out_Result) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		    else

		        ProjectM.ReferencedAssetUtility.AnalyzeNonGameObject(rootAsset, objectToTest, testConfig, out_Result) //(Object rootAsset, Object objectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)
		    endif
            
		    return


