Type: GameDataCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
	System.String GetName()
		return "GameData"



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)

		checker.CheckChildDictionaryCompatibility<System.String, ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		checker.CheckChildDictionaryCompatibility<System.String, ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation>()

		checker.CheckChildDictionaryCompatibility<ProjectM.PrefabGUID, ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>()
		return
		throw new System.NullReferenceException()


