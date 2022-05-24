Type: WorldVFXSpawnAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSpawnAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Collections.Generic.List`1<Unity.Mathematics.float3> vFXSpawnTranslationOffsets = this.VFXSpawnTranslationOffsets
		UnityEngine.GameObject spawnedVisualEffect = this.SpawnedVisualEffect

		System.Boolean boolean = UnityEngine.Object.op_Implicit(spawnedVisualEffect) //(Object exists)

		if (boolean != False)
		    ProjectM.WorldVFXSpawn worldVFXSpawn = new ProjectM.WorldVFXSpawn()

		    worldVFXSpawn..ctor()
		    UnityEngine.GameObject spawnedVisualEffect2 = this.SpawnedVisualEffect
		    worldVFXSpawn.SpawnedVisualEffect = spawnedVisualEffect2
		    System.Collections.Generic.List`1<Unity.Mathematics.float3> vFXSpawnTranslationOffsets2 = this.VFXSpawnTranslationOffsets

		    Unity.Mathematics.float3[] float3Array = vFXSpawnTranslationOffsets2.ToArray()
		    worldVFXSpawn.VFXSpawnTranslationOffsets = float3Array

		    [instruction error - managed method being called is null]
		    worldVFXSpawn.SpawnCooldownOffsetRange = float3Array
		    worldVFXSpawn.SpawnCooldownOffsetRange.y = 0
		    System.Single spawnCooldown = this.SpawnCooldown
		    worldVFXSpawn.SpawnCooldown = spawnCooldown

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.WorldVFXSpawn>(dstManager, entity, worldVFXSpawn) //(EntityManager manager, Entity entity, T componentData)
		    return
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		UnityEngine.GameObject gameObject2 = base.gameObject

		System.String name2 = gameObject2.name

		System.String string = System.String.Concat(name2, " is set to have a WorldVFX spawn but has no possible spawn positions set. Exiting conversion early.") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSpawnAuthoring
	System.Void OnDrawGizmos()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.Gizmos.set_color()
		System.Collections.Generic.List`1<Unity.Mathematics.float3> vFXSpawnTranslationOffsets = this.VFXSpawnTranslationOffsets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]
		    System.Single single = this.VFXSpawnScale.z
		      = boolean.

		    UnityEngine.Gizmos.DrawWireCube()
		endif
        

		.Dispose()

		if (local15 != 0)
            goto INSN_184A71F84
        endif
		return

		INSN_184A71F84:



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSpawnAuthoring
	System.Void .ctor()
		System.Collections.Generic.List`1<Unity.Mathematics.float3> list = new System.Collections.Generic.List`1<Unity.Mathematics.float3>()

		list..ctor()
		this.VFXSpawnTranslationOffsets = list
		this.VFXSpawnScale.z = local3
		this.SpawnCooldownOffsetRange = 1065353216
		this.SpawnCooldownOffsetRange.y = 3
		this.SpawnCooldown = 10

		base..ctor()
		return


