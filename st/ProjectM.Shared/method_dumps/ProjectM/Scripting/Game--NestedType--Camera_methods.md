Type: Camera


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Camera
	static System.Void RotateCameraToWorldSpaceYaw(ProjectM.Scripting.ClientGameManager game, System.Single yaw)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		ProjectM.Scripting.Game/Camera.RotateCameraToWorldSpaceYaw(_EntityManager, yaw) //(EntityManager entityManager, Single yaw)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Camera
	static System.Void RotateCameraToWorldSpaceYaw(Unity.Entities.EntityManager entityManager, System.Single yaw)
		ulong local3 = 0

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    ProjectM.TopdownCameraState componentData = .GetComponentData<ProjectM.TopdownCameraState>()

		    .SetComponentData<ProjectM.TopdownCameraState>()
		else
		endif
        

		.Dispose()

		if (constant28 != 0)
            goto INSN_18077F14F
        endif
		return

		INSN_18077F14F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Camera
	static System.Void RotateCamera(Unity.Entities.EntityManager entityManager, System.Single yaw, Unity.Entities.Entity topdownCameraEntity)

		ProjectM.TopdownCameraState componentData = .GetComponentData<ProjectM.TopdownCameraState>()
		System.Boolean instantJump = componentData.InstantJump

		.SetComponentData<ProjectM.TopdownCameraState>()
		return


