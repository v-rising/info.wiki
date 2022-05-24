Type: PerformanceMonitoringUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceMonitoringUtility
	static System.Single GetClientFrameTimeMs(Unity.Entities.World world)

		ProjectM.ClientInitializationSystemGroup existingSystem = world.GetExistingSystem<ProjectM.ClientInitializationSystemGroup>()

		ProjectM.ClientSimulationSystemGroup existingSystem2 = world.GetExistingSystem<ProjectM.ClientSimulationSystemGroup>()

		ProjectM.ClientPresentationSystemGroup existingSystem3 = world.GetExistingSystem<ProjectM.ClientPresentationSystemGroup>()

		if (existingSystem != 0)

		    if (existingSystem2 != 0)

		        if (existingSystem3 != 0)
		            System.Single local4 =  * 1000
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5
		        throw new System.NullReferenceException()


