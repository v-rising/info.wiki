Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring/Server
	static System.Void MultiShotSpawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& castData)
		ulong local3 = 0

		if (castData.WasInterrupted == local3)

		    System.Boolean boolean = game.TryGetComponent<ProjectM.EntityOwner>()

		    if (boolean != False)

		        System.Boolean boolean2 = game.TryGetComponents<ProjectM.EntityAimData, Unity.Transforms.Translation>()

		        if (boolean2 != False)

		            ProjectM.Gameplay.Scripting.SmurfMultiShot_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.SmurfMultiShot_DataServer>()

		            Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		            ulong local10 = 0
		            Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		            [instruction error - managed method being called is null]

		            ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		            ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate onPlacementResultDelegate = new ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate()
		            ulong local28 = 0

		            onPlacementResultDelegate..ctor(local28, {'OnGetPlacementResult' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            ProjectM.CastleBuilding.Placement.ServerGameManagerGetPlacementResult.GetPlacementResultsAsync()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring/Server
	static System.Void OnGetPlacementResult(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.CastleBuilding.Placement.PlacementResult placementResult)
		ulong local3 = 0

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (local3 != 0)

		    System.Boolean boolean = game.TryGetComponents<ProjectM.EntityAimData, Unity.Transforms.Translation>()

		    if (boolean != False)

		        ProjectM.Gameplay.Scripting.SmurfMultiShot_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.SmurfMultiShot_DataServer>()
		          = placementResult.

		        System.Int32 length = .Length

		        if (length == 0)
                    goto INSN_181CE6999
                endif

		        System.Boolean boolean2 = .TryGetAimDirectionPlane()

		        if (boolean2 == False)
		        endif
                

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.LookRotation()
		        System.Single local30 =  * 0.5

		        Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()

		        if (constant34 <= 0)
                    goto INSN_181CE6974
                endif

		        Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (entity == 0)
                    goto INSN_181CE693F
                endif

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        INSN_181CE693F:

		        Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()

		        if (entity != 0)
                    goto INSN_181CE68F0
                endif

		        INSN_181CE6974:
		    endif
            
		    return

		    INSN_181CE6999:

		    UnityEngine.Debug.Log("SmurfMultiShot requires water test - Invalid placement!") //(Object message)

		    UnityEngine.Debug.Log("SmurfMultiShot requires water test - No placement result!") //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring/Server
	System.Void .ctor()

		base..ctor()
		return


