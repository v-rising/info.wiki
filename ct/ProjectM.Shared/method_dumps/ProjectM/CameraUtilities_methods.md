Type: CameraUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.CameraUtilities
	static UnityEngine.Camera FindActiveCamera(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityQuery cameraUserQuery)
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.CameraUser> nativeArray = .ToComponentDataArray<ProjectM.CameraUser>()

		while (local3 < )

		    System.Boolean boolean = .HasComponent<ProjectM.HybridCamera>()

		    if (boolean != False)

		        ProjectM.HybridCamera sharedComponentData = .GetSharedComponentData<ProjectM.HybridCamera>()

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		        if (boolean2 != False)

		            UnityEngine.Camera component = local8.GetComponent<UnityEngine.Camera>()
		        endif
                
		        ulong local15 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(local3, local15) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_1827B9460
                endif
		    else
		        local3 += 1
		    endwhile
            
		endif
        
		throw new System.MissingMethodException()

		if (local18 != 0)
            goto INSN_1827B94B1
        endif
		return local3
		throw new System.NullReferenceException()

		INSN_1827B94B1:


