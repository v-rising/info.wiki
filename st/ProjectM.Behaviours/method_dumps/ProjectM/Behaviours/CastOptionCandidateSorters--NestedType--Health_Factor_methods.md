Type: Health_Factor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionCandidateSorters/Health_Factor
	static System.Single GetHealthFactor(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>& getHealth, Unity.Entities.Entity entity)
		  = getHealth.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
		    return constant9
		endif
        
		  = getHealth.

		T item = .Item
		  = .

		[instruction error - managed method being called is null]
		return constant16



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionCandidateSorters/Health_Factor
	System.Void Sort(Unity.Collections.NativeList`1<ProjectM.CastResult>& candidates, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> getHealth)
		Unity.Entities.LookupCache m_Cache = getHealth.m_Cache

		Unity.Collections.NativeSortExtension.Sort<ProjectM.CastResult, ProjectM.Behaviours.CastOptionCandidateSorters/Health_Factor/Sorter>()
		return


