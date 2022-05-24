Type: NetworkedSubScenePrefabSpawning


	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedSubScenePrefabSpawning
	static System.Void InstantiatePrefabAndNetworkedChildren(EntityCommandBufferSafe spawnCommandBuffer, ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors& spawnAccessors, Unity.Entities.Entity prefab, Unity.Transforms.Translation translation, Unity.Transforms.Rotation rotation, ProjectM.Team team, System.Boolean setUserOwner, Unity.Entities.Entity userOwner, System.Boolean hasStaticTransformIndex, ProjectM.StaticTransformIndex staticTransformIndex, System.Nullable`1<ProjectM.Gameplay.Script_InspectTarget_Data> inspectTargetData)
		  = spawnAccessors.
		ulong local12 = 0

		System.Boolean boolean = .HasComponent(prefab) //(Entity entity)

		if (boolean == False)
		else
		      = spawnAccessors.

		    ProjectM.Tiles.NetworkedPrefabChildren item = .Item

		    ProjectM.Tiles.NetworkedPrefabChildrenData value = .Value

		    if (value.OnlySpawnChildren != local12)
                goto INSN_183641F87
            endif
		endif
        

		Unity.Entities.Entity entity = spawnCommandBuffer.Instantiate(prefab) //(Entity e)

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		  = boolean.

		[instruction error - managed method being called is null]

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local21 = 0

		..ctor()
		  = boolean.

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = spawnCommandBuffer.HasComponent(prefab) //(Entity entity)

		if (boolean2 == False)
            goto INSN_183641D88
        endif

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_183641D88:

		System.Boolean boolean3 = spawnCommandBuffer.HasComponent(prefab) //(Entity entity)

		if (boolean3 == False)
            goto INSN_183641DFB
        endif

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		  = boolean.

		[instruction error - managed method being called is null]

		INSN_183641DFB:

		System.Boolean boolean4 = spawnCommandBuffer.HasComponent(prefab) //(Entity entity)

		[instruction error - managed method being called is null]
		  = boolean4.

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = spawnCommandBuffer.HasComponent(prefab) //(Entity entity)

		if (boolean5 == False)
            goto INSN_183641F28
        endif

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		  = boolean5.

		[instruction error - managed method being called is null]

		INSN_183641F28:

		if ( == 0)
            goto INSN_183641F7D
        endif

		T value2 = spawnCommandBuffer.Value

		spawnCommandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_183641F7D:
		ulong local50 = 0

		INSN_183641F87:

		if (SetComponent == 0)
            goto INSN_1836421DD
        endif

		ProjectM.Tiles.NetworkedPrefabChildrenData value3 = spawnCommandBuffer.Value

		if ( <= 0)
            goto INSN_1836421DD
        endif

		ProjectM.Tiles.NetworkedPrefabData item2 = value3.Item

		System.Boolean boolean6 = value3.TryGetValue()

		if (boolean6 == False)
            goto INSN_18364217B
        endif

		[instruction error - managed method being called is null]
		  = boolean6.
		  = boolean6.

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()
		ulong local59 = 0
		  = local59.
		ulong local60 = 0

		ProjectM.NetworkedSubScenePrefabSpawning.InstantiatePrefabAndNetworkedChildren()

		INSN_18364217B:

		System.String string = System.String.Format("InstantiatePrefabAndNetworkedChildren - Could not find child prefab with GUID {0} that was requested to be spawned", local60) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		local50 += 1

		INSN_1836421DD:
		return


