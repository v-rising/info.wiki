Type: DataAccessors


	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors
	static ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors Create(Unity.Entities.ComponentSystemBase componentSystemBase, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Tiles.NetworkedPrefabChildren>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.StaticTransformCompatible>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		componentSystemBase. = constant31
		componentSystemBase.m_StatePtr = m_Cache5
		componentSystemBase. = constant31
		componentSystemBase. = m_Cache5
		componentSystemBase. = constant31
		componentSystemBase. = m_Cache5
		componentSystemBase. = constant31
		componentSystemBase. = constant31
		componentSystemBase. = m_Cache5
		componentSystemBase. = constant31
		componentSystemBase. = m_Cache5
		return componentSystemBase
		throw new System.NullReferenceException()


