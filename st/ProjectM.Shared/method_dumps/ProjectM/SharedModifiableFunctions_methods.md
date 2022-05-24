Type: SharedModifiableFunctions


	Generated Pseudocode:

	Declaring Type: ProjectM.SharedModifiableFunctions
	static System.UInt16 GetNewModifiableValueId(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.SharedModifiableFunctions/ModifiableValueIds>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.SharedModifiableFunctions/ModifiableValueIds>(entity) //(Entity entity)
		else

		    ProjectM.SharedModifiableFunctions/ModifiableValueIds componentData = .GetComponentData<ProjectM.SharedModifiableFunctions/ModifiableValueIds>(entity) //(Entity entity)
		endif
        
		componentData += 1

		.SetComponentData<ProjectM.SharedModifiableFunctions/ModifiableValueIds>(entity, componentData) //(Entity entity, T componentData)
		return componentData


