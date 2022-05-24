Type: AIDebugUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AIDebugUtility
	static System.Void SetDebugTarget(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, System.Int32 scrubSnapshotCount)
		ulong local3 = 0

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.ShowPathfindingDebugGrid>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.AiDebugTarget>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubData>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubBuffer>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubBlackboardBuffer>(entityManager) //(EntityManager entityManager)

		System.Boolean boolean = entityManager.HasComponent<Stunlock.Sequencer.BlackboardElement>(target) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = entityManager.AddComponent<ProjectM.Behaviours.AiDebugTarget>(target) //(Entity entity)

		    System.Boolean boolean3 = entityManager.AddComponentData<ProjectM.ShowPathfindingDebugGrid>()

		    if (scrubSnapshotCount != 0)

		        Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer = entityManager.GetBuffer<Stunlock.Sequencer.BlackboardElement>(target) //(Entity entity)

		        System.Int32 length = entityManager.Length
		        ulong local9 = 0

		        System.Boolean boolean4 = entityManager.AddComponentData<ProjectM.Behaviours.BehaviourTreeDebugScrubData>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeDebugScrubBuffer> dynamicBuffer = entityManager.AddBuffer<ProjectM.Behaviours.BehaviourTreeDebugScrubBuffer>(target) //(Entity entity)

		        if ( > 0)

		            System.Int32 int32 = entityManager.Add(target) //(T elem)
		            local9 += 1
		            local9 += length
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeDebugScrubBlackboardBuffer> dynamicBuffer2 = entityManager.AddBuffer<ProjectM.Behaviours.BehaviourTreeDebugScrubBlackboardBuffer>(target) //(Entity entity)
		        System.Int32 local16 = length * scrubSnapshotCount

		        entityManager.ResizeUninitialized(local16) //(Int32 length)

		        Unity.Collections.NativeArray`1<T> nativeArray = entityManager.AsNativeArray()

		        SLSNativeArrayExtensions.Clear<ProjectM.Behaviours.BehaviourTreeDebugScrubBlackboardBuffer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AIDebugUtility
	static System.Void RemoveDebugTarget(Unity.Entities.EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.ShowPathfindingDebugGrid>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.AiDebugTarget>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubData>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubBuffer>(entityManager) //(EntityManager entityManager)

		ProjectM.Behaviours.AIDebugUtility.RemoveAllComponents<ProjectM.Behaviours.BehaviourTreeDebugScrubBlackboardBuffer>(entityManager) //(EntityManager entityManager)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AIDebugUtility
	static System.Void RemoveAllComponents(Unity.Entities.EntityManager entityManager)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()


