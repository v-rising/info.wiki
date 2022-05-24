Type: PrefabInformation


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation
	System.String GetName()

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)

		[instruction error - managed method being called is null]

		if ("LinkedEntities" != 0)

		    System.String string = System.String.Format()
		    System.String prefabName = previousVersion.PrefabName

		    System.String string2 = System.String.Format("PrefabGUID:{0},Name:{1}", "PrefabGUID:{0},Name:{1}", prefabName) //(String format, Object arg0, Object arg1)

		    System.String string3 = System.String.Concat("Prefabs had different PrefabGUIDs. Prefab1: ", string, ", Prefab2: ", string2) //(String str0, String str1, String str2, String str3)
		    System.Int32 2 = 2

		    checker.CompatibilityIssue(2, string3) //(PersistenceIssueType persistenceIssueType, String issue)
		endif
        
		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype prefabArchetype = previousVersion.PrefabArchetype
		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype prefabArchetype2 = this.PrefabArchetype

		checker.CheckCanLoadFromSave<ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype>(prefabArchetype2, prefabArchetype) //(T loaderVersion, T saveVersion)

		checker.CheckChildArrayCompatibility<ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype>()
		return
		throw new System.NullReferenceException()


