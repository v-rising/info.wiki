Type: CritterSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.CritterSpawn
	System.Object System.ICloneable.Clone()
		ProjectM.CritterSpawn critterSpawn = new ProjectM.CritterSpawn()

		critterSpawn..ctor()
		ProjectM.PrefabGUID[] critterGUIDs = this.CritterGUIDs

		ProjectM.PrefabGUID[] prefabGUIDArray = System.Linq.Enumerable.ToArray<ProjectM.PrefabGUID>(critterGUIDs) //(IEnumerable`1 source)
		critterSpawn.CritterGUIDs = prefabGUIDArray
		System.Single spawnAreaWidth = this.SpawnAreaWidth
		critterSpawn.SpawnAreaWidth = spawnAreaWidth
		System.Single offsetStrength = this.OffsetStrength
		critterSpawn.OffsetStrength = offsetStrength
		return critterSpawn
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterSpawn
	System.Void .ctor()

		base..ctor()
		return


