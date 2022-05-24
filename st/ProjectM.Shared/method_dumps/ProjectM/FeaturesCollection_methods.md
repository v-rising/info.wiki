Type: FeaturesCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.FeaturesCollection
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.FeaturesCollection
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.ScriptableObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		ProjectM.Feature[] entries = this.Entries

		if (entries != 0)

		    while (1 < entries.Length)
		        ProjectM.Feature feature = entries[]

		        if (feature != 0)
		        else
		            ulong local6 = 0
		        endif
                
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(local6, local8) //(Object x, Object y)

		        if (boolean == False)
                    goto INSN_184B17750
                endif

		        System.String string = System.String.Format("Element[{0}].Prefab is null or missing.", local11) //(String format, Object arg0)
		        ulong local15 = 0
		        System.Int32 12 = 12

		        ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(12, string, local15) //(IssueCategory category, String title, Object asset)

		        outIssues.Add(contentIssue) //(T item)

		        INSN_184B17750:
		        ProjectM.Feature[] entries2 = this.Entries
		         += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeaturesCollection
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.FeatureCollectionComponent featureCollectionComponent = new ProjectM.FeatureCollectionComponent()

		featureCollectionComponent..ctor()
		featureCollectionComponent.Asset = this
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.FeatureCollectionComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeaturesCollection
	System.Void .ctor()

		base..ctor()
		return


