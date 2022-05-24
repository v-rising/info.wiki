Type: Entry


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnTableGroupData/Entry
	ProjectM.SpawnTableGroupData/Entry Clone()
		ProjectM.SpawnTableGroupData/Entry entry = new ProjectM.SpawnTableGroupData/Entry()
		entry.SpawnChanceWeight = 1
		entry.Amount = 1

		entry..ctor()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> weakAssetReference = new ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>()

		weakAssetReference..ctor()
		entry.EntryPrefab = weakAssetReference
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> entryPrefab = this.EntryPrefab
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> entryPrefab2 = entry.EntryPrefab

		if (entryPrefab != 0)
		      = entryPrefab.
		endif
        
		entryPrefab2. = entryPrefab
		System.Single spawnChanceWeight = this.SpawnChanceWeight
		entry.SpawnChanceWeight = spawnChanceWeight
		System.Int32 amount = this.Amount
		entry.Amount = amount
		System.Boolean overrideSpawnBlockingRadius = this.OverrideSpawnBlockingRadius
		entry.OverrideSpawnBlockingRadius = overrideSpawnBlockingRadius
		System.Single spawnBlockingRadius = this.SpawnBlockingRadius
		entry.SpawnBlockingRadius = spawnBlockingRadius
		return entry
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnTableGroupData/Entry
	System.Void .ctor()
		this.SpawnChanceWeight = 1
		this.Amount = 1

		base..ctor()
		return


