Type: CastOptionsUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionsUtility
	static Unity.Entities.Entity FindStateEntity(Unity.Entities.Entity subject, Unity.Entities.Entity castOptionsPrefabEntity, Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.CastOptionStateBuffer> getCastOptionStateBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState> getBehaviourTreeState)
		ulong local4 = 0

		System.Boolean boolean = getCastOptionStateBuffer.HasComponent(castOptionsPrefabEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Behaviours.BehaviourTreeState item = getBehaviourTreeState.Item
		    ProjectM.Behaviours.GenericEnemyState local7 = item.Value

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item3 = .Item
		          = .

		        if (local7 == )
                    goto INSN_1828348F3
                endif
		        local9 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local14 = 0

		    [instruction error - managed method being called is null]
		    return boolean

		    INSN_1828348F3:
		    System.Int32 local15 = castOptionsPrefabEntity.Index

		    T item4 = .Item
		      = .



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionsUtility
	static Unity.Entities.Entity FindStateEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity subject, Unity.Entities.Entity castOptionsPrefabEntity)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.Behaviours.CastOptionStateBuffer>(castOptionsPrefabEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Behaviours.BehaviourTreeState componentData = .GetComponentData<ProjectM.Behaviours.BehaviourTreeState>(subject) //(Entity entity)
		    ProjectM.Behaviours.GenericEnemyState local6 = componentData.Value

		    Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionStateBuffer> buffer = .GetBuffer<ProjectM.Behaviours.CastOptionStateBuffer>()
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        if (local6 == )
                    goto INSN_182834769
                endif
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local13 = 0

		    [instruction error - managed method being called is null]
		    return boolean

		    INSN_182834769:
		    System.Int32 local14 = castOptionsPrefabEntity.Index

		    T item2 = .Item
		      = .
		    return constant30


