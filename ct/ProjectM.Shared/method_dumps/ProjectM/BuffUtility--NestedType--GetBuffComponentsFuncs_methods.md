Type: GetBuffComponentsFuncs


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
	static ProjectM.BuffUtility/GetBuffComponentsFuncs Create(Unity.Entities.ComponentSystemBase system)
		ulong local1 = 0

		System.Boolean boolean = il2cppMethodInfo.HasSingleton<ProjectM.LogEntitySpawnDestroy>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Age> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Age>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BuffCategory> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.BuffCategory>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buffable> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Buffable>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Knockback> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Knockback>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.LifeTime>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BuffResistances> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.BuffResistances>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity9.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AttachedBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.BuffResistanceElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.BuffResistanceElement>()
		System.Int64 local36 = 2
		  = bufferFromEntity2.
		system. = constant50
		system. = m_Cache2
		system. = constant50
		system. = m_Cache2
		system. = constant50
		system. = m_Cache2
		system. = constant50
		system. = m_Cache2

		if (il2cppMethodInfo == 0)
		    system. = constant50
		    system.m_StatePtr = m_Cache2
		    system. = constant50
		    system. = m_Cache2
		    system. = constant50
		    system. = m_Cache2
		    system. = constant50
		    system. = local36
		    return system
		    throw new System.NullReferenceException()


