Type: Health_Absolute


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionCandidateSorters/Health_Absolute
	static System.Single HealthOf(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>& getHealth, Unity.Entities.Entity entity)
		  = getHealth.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = getHealth.

		    T item = .Item
		    return constant13
		endif
        
		return constant15



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionCandidateSorters/Health_Absolute
	System.Void Sort(Unity.Collections.NativeList`1<ProjectM.CastResult>& candidates, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth)
		Unity.Entities.LookupCache m_Cache = getHealth.m_Cache

		Unity.Collections.NativeSortExtension.Sort<ProjectM.CastResult, ProjectM.Behaviours.CastOptionCandidateSorters/Health_Absolute/Sorter>()
		return


