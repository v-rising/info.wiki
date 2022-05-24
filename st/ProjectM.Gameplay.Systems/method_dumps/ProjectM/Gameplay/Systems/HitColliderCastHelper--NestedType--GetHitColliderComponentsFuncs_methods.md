Type: GetHitColliderComponentsFuncs


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs
	static ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs Create(Unity.Entities.ComponentSystemBase system, System.Double serverTime)

		Unity.Entities.World world = .World
		ulong local4 = 0

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		if (isServerWorld == False)

		    UnityEngine.Debug.LogError("GetHitColliderComponentFuncs - Certain Components in this only exists on server, and this wasn't created in a server world.") //(Object message)
		endif
        

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>(local4) //(Boolean isReadOnly)
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.LastTranslation>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityOwner>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.EntityAimData>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AoETargetImportance> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.AoETargetImportance>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Health>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.EntityCategory>(local4) //(Boolean isReadOnly)

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>(local4) //(Boolean isReadOnly)
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity9 = .GetComponentDataFromEntity<Unity.Entities.Disabled>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.IgnoreHitsPerTarget> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.Shared.IgnoreHitsPerTarget>(local4) //(Boolean isReadOnly)

		Unity.Entities.BufferFromEntity`1<ProjectM.Shared.IgnoreHitsPerTargetElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Shared.IgnoreHitsPerTargetElement>(local4) //(Boolean isReadOnly)
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityOwner> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.AbilityOwner>(local4) //(Boolean isReadOnly)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.SpellGroup> componentDataFromEntity12 = .GetComponentDataFromEntity<ProjectM.Shared.SpellGroup>(local4) //(Boolean isReadOnly)
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity12.m_Cache
		system. = constant68
		system. = m_Cache2
		system. = constant68
		system. = m_Cache2
		system. = constant68
		system. = m_Cache2
		system. = constant68
		system. = m_Cache2
		system. = constant68
		system.m_StatePtr = m_Cache2
		system. = constant68
		system. = m_Cache2
		system. = constant68
		system. = local11
		return system
		throw new System.NullReferenceException()


