Type: GameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayEvent
	static System.Void Create(Unity.Entities.EntityCommandBuffer commandBuffer, ProjectM.GameplayEventId id, Unity.Entities.Entity spellSource, ProjectM.EntityOwner entityOwner, Unity.Entities.Entity spellTarget, Unity.Entities.Entity target, Unity.Mathematics.float3 originPos, Unity.Mathematics.float3 pos, Unity.Mathematics.quaternion rotation, System.Int32 callerLineNumber)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AddComponent<ProjectM.GameplayEvent>()

		commandBuffer.AddComponent<ProjectM.EntityOwner>(entity, entityOwner) //(Entity e, T component)
		return


