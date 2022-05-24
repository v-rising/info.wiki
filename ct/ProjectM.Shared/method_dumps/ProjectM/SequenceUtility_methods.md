Type: SequenceUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static System.Void PlayImpactSequence(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.PrefabGUID impactMappingGuid, Unity.Entities.Entity target, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, ProjectM.SequenceGUID impactSequenceGuid, System.Boolean skipMaterialSequence)
		System.Int32 local8 = impactMappingGuid.GuidHash
		ulong local10 = 0

		System.Boolean boolean = prefabLookupMap.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = prefabLookupMap.HasComponent<ProjectM.Sequencer.ImpactMaterial>(target) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Sequencer.ImpactMaterial componentData = .GetComponentData<ProjectM.Sequencer.ImpactMaterial>(target) //(Entity entity)
		        System.Boolean playOnSelf = componentData.PlayOnSelf

		        if (playOnSelf != local10)

		            System.Boolean boolean3 = playOnSelf.HasComponent<Unity.Transforms.Translation>(target) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(target) //(Entity entity)
		                  = componentData2.
		                local8. = componentData2
		            endif
                    

		            Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(target) //(Entity entity)
		              = local8.
		              = componentData3.

		            if (boolean3 != False)
                        goto INSN_182EE0AC5
                    endif

		            if (boolean3 != False)
                        goto INSN_182EE0ABB
                    endif

		            INSN_182EE0ABB:

		            if (1 == 0)
                        goto INSN_182EE0BF2
                    endif

		            INSN_182EE0AC5:

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		            System.Single single = float3.z

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		            [instruction error - managed method being called is null]
		              = quaternion.
		              = local8.
		            local8. = quaternion
		        endif
                

		        System.Boolean boolean4 = prefabLookupMap.TryGetValue()

		        if (boolean4 == False)
                    goto INSN_182EE0C43
                endif
		          = local8.

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		        INSN_182EE0C43:

		        if (local10 == 0)
                    goto INSN_182EE0D66
                endif

		        System.Boolean boolean5 = prefabLookupMap.HasComponent<ProjectM.Sequencer.ImpactMaterialMappingBuffer>(target) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_182EE0D66
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> buffer = prefabLookupMap.GetBuffer<ProjectM.Sequencer.ImpactMaterialMappingBuffer>(target) //(Entity entity)

		        System.Int32 length = prefabLookupMap.Length

		        if (length <= 0)
                    goto INSN_182EE0D66
                endif

		        ProjectM.Sequencer.ImpactMaterialMappingBuffer item = prefabLookupMap.Item

		        if (item != local10)
                    goto INSN_182EE0D4C
                endif

		        ProjectM.Sequencer.ImpactMaterialMappingBuffer item2 = prefabLookupMap.Item
		        ProjectM.Sequencer.ImpactMaterialType local34 = item2.Type

		        System.Boolean boolean6 = prefabLookupMap.TryGetValue()

		        if (boolean6 == False)
                    goto INSN_182EE0D4C
                endif
		          = local8.

		        ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> buffer2 = .GetBuffer<ProjectM.Sequencer.ImpactMaterialMappingBuffer>()

		        INSN_182EE0D4C:
		        local10 += 1

		        System.Int32 length2 = .Length

		        INSN_182EE0D66:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity sequencePrefab, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation)
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyWhenSequenceIsDestroyed>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyState>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyData>()
		local4[5] = componentType6

		Unity.Entities.Entity entity = .CreateEntity(local4) //(ComponentType[] types)
		System.Single single = position.z

		.SetComponentData<Unity.Transforms.Translation>()

		.SetComponentData<Unity.Transforms.Rotation>()

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(entity) //(Entity entity)
		  = componentData.

		Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>(entity) //(Entity entity)
		ulong local17 = 0

		[instruction error - managed method being called is null]

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		System.Boolean boolean = local4.HasComponent<Stunlock.Sequencer.SequenceDebugInfo>(sequencePrefab) //(Entity entity)

		if (boolean != False)

		    Stunlock.Sequencer.SequenceDebugInfo componentData3 = local4.GetComponentData<Stunlock.Sequencer.SequenceDebugInfo>(sequencePrefab) //(Entity entity)
		      = componentData3.
		    System.Boolean infiniteDuration = componentData3.InfiniteDuration
		      = componentData3.

		    if (infiniteDuration != False)
		          = componentData3.
		          = componentData3.

		        System.String string = System.String.Format("Playing infinite sequence {0} on prefab {1} that will wait until sequence is destroyed, and hence never be destroyed.", infiniteDuration, infiniteDuration) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		endif
        

		Unity.Entities.World world = local4.World

		Unity.Core.TimeData time = world.Time

		Unity.Entities.World world2 = world.World

		Unity.Core.TimeData time2 = world2.Time

		world2.SetComponentData<ProjectM.DestroyWhenSequenceIsDestroyed>()
		return sequenceState
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetEntity, Unity.Entities.Entity sequencePrefab, Unity.Entities.Entity secondaryTargetEntity)

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>()

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		return sequenceState



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetEntity, Unity.Entities.Entity sequencePrefab, Unity.Transforms.Translation translation, Unity.Transforms.Rotation rotation, Unity.Entities.Entity secondaryTargetEntity)
		. = 0
		  = translation.

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		return sequenceState



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity targetEntity, Unity.Entities.Entity sequencePrefab, Unity.Transforms.Translation translation, Unity.Transforms.Rotation rotation)
		  = translation.

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		return sequenceState



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetEntity, Unity.Entities.Entity sequencePrefab, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, System.Boolean oneShot, Unity.Entities.Entity secondaryTargetEntity)
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    UnityEngine.Debug.LogError("Trying to PlaySequence on a target that is Entity.Null") //(Object message)
		endif
        

		System.Boolean boolean = targetEntity.HasComponent<Stunlock.Sequencer.SequenceInstance>(sequencePrefab) //(Entity entity)

		if (boolean == False)
            goto INSN_182EE1943
        endif
		ulong local12 = 0

		Unity.Entities.Entity entity = targetEntity.Instantiate(sequencePrefab) //(Entity srcEntity)
		ulong local14 = 0

		targetEntity.SetComponentData<Stunlock.Sequencer.SequenceInstance>(entity, local12) //(Entity entity, T componentData)
		ulong local15 = 0

		targetEntity..ctor(targetEntity) //(Entity parent)

		targetEntity.SetComponentData<ProjectM.Attach>(entity, local15) //(Entity entity, T componentData)
		System.Single single = position.z

		targetEntity.SetComponentData<Unity.Transforms.Translation>()

		targetEntity.SetComponentData<Unity.Transforms.Rotation>()
		ulong local18 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (single == 0)
            goto INSN_182EE1923
        endif

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit(local18) //(String b)
		  = fixedString64.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		INSN_182EE1923:
		return entity

		INSN_182EE1943:

		System.String string = System.String.Format("Trying to PlaySequence with a sequencePrefab that is missing a SequenceInstance component. Prefab entity index: {0}", entity) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceUtility
	static ProjectM.SequenceState PlaySequence(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity targetEntity, Unity.Entities.Entity sequencePrefab, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, System.Boolean oneShot, Unity.Entities.Entity secondaryTargetEntity)
		ulong local7 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ("Trying to PlaySequence on a target that is Entity.Null" != 0)

		    UnityEngine.Debug.LogError("Trying to PlaySequence on a target that is Entity.Null") //(Object message)
		endif
        

		Unity.Entities.Entity entity = commandBuffer.Instantiate(sequencePrefab) //(Entity e)
		ulong local12 = 0

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		..ctor(targetEntity) //(Entity parent)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		System.Single single = position.z

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity


