Type: InputHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.InputHelper
	static ProjectM.InputSystem GetInputSystem()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    ProjectM.InputSystem existingSystem = world.GetExistingSystem<ProjectM.InputSystem>()
		    return existingSystem
		endif
        

		UnityEngine.Debug.LogError("Could not find Default World!") //(Object message)
		throw new System.NullReferenceException()


