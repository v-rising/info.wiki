Type: WorldVFXSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSpawn
	System.Object Clone()
		ProjectM.WorldVFXSpawn worldVFXSpawn = new ProjectM.WorldVFXSpawn()

		worldVFXSpawn..ctor()
		UnityEngine.GameObject spawnedVisualEffect = this.SpawnedVisualEffect
		worldVFXSpawn.SpawnedVisualEffect = spawnedVisualEffect
		Unity.Mathematics.float3[] vFXSpawnTranslationOffsets = this.VFXSpawnTranslationOffsets

		Unity.Mathematics.float3[] float3Array = System.Linq.Enumerable.ToArray<Unity.Mathematics.float3>(vFXSpawnTranslationOffsets) //(IEnumerable`1 source)
		worldVFXSpawn.VFXSpawnTranslationOffsets = float3Array
		Unity.Mathematics.float2 spawnCooldownOffsetRange = this.SpawnCooldownOffsetRange
		System.Single single = this.SpawnCooldownOffsetRange.y
		worldVFXSpawn.SpawnCooldownOffsetRange = spawnCooldownOffsetRange
		worldVFXSpawn.SpawnCooldownOffsetRange.y = single
		System.Single spawnCooldown = this.SpawnCooldown
		worldVFXSpawn.SpawnCooldown = spawnCooldown
		return worldVFXSpawn
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldVFXSpawn
	System.Void .ctor()

		base..ctor()
		return


