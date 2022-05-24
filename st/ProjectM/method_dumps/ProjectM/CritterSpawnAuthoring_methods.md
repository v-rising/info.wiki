Type: CritterSpawnAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CritterSpawnAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Collections.Generic.List`1<ProjectM.CritterGroupAuthoring> spawnableCritters = this.SpawnableCritters
		System.Collections.Generic.List`1<ProjectM.PrefabGUID> list = new System.Collections.Generic.List`1<ProjectM.PrefabGUID>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.CritterGroupAuthoring> spawnableCritters2 = this.SpawnableCritters
		ulong local7 = 0
		System.Int32 32 = 32

		while (local7 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = spawnableCritters2._items
		     local10 = _items[]

		    UnityEngine.GameObject gameObject = local10.gameObject

		    ProjectM.PrefabGuidComponent component = gameObject.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 count = component.Count
		    local7 = count

		    list.Add()
		    System.Collections.Generic.List`1<ProjectM.CritterGroupAuthoring> spawnableCritters3 = this.SpawnableCritters
		    local7 += 1
		     += 8
		endwhile
        
		ProjectM.CritterSpawn critterSpawn = new ProjectM.CritterSpawn()

		critterSpawn..ctor()

		ProjectM.PrefabGUID[] prefabGUIDArray = list.ToArray()
		critterSpawn.CritterGUIDs = prefabGUIDArray
		System.Single critterSpawnAreaEndDist = this.CritterSpawnAreaEndDist
		System.Single local21 = critterSpawnAreaEndDist * 0.5
		critterSpawn.SpawnAreaWidth = local21
		System.Single critterSpawnAreaStartDist = this.CritterSpawnAreaStartDist
		System.Single local23 = critterSpawnAreaStartDist * 0.5
		critterSpawn.OffsetStrength = local23

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.CritterSpawn>(dstManager, entity, critterSpawn) //(EntityManager manager, Entity entity, T componentData)
		return

		UnityEngine.GameObject gameObject2 = base.gameObject

		System.String name = gameObject2.name

		System.String string = System.String.Concat("Failed CritterSpawnAuthoring Conversion of ", name, ", SpawnableCritters list was empty") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterSpawnAuthoring
	System.Void OnDrawGizmosSelected()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterSpawnAuthoring
	System.Void .ctor()
		this.CritterSpawnAreaStartDist = 1
		this.CritterSpawnAreaEndDist = 3

		base..ctor()
		return


