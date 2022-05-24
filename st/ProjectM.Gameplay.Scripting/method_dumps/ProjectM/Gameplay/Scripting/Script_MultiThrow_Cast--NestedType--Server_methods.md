Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast/Server
	static System.Void MultiThrowSpawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)
		ulong local3 = 0

		if (data.WasInterrupted == local3)

		    System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast_DataServer>()

		    if (boolean != False)

		        ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast/Server.SpawnCluster(game, self, local3) //(ServerGameManager& game, SelfServer& self, Script_MultiThrow_Cast_DataServer dataServer)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast/Server
	static System.Void SpawnCluster(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast_DataServer dataServer)
		ulong local3 = 0
		ulong local4 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local3 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (local3 != 0)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local3 != 0)
		            ulong local5 = 0

		            Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		            System.UInt32 local7 = random.state
		            System.Boolean individualRandom = dataServer.IndividualRandom

		            if (individualRandom == local4)
		            else
		                System.Single local13 =  * 0.5
		            endif
                    

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()
		            System.Boolean individualRandom2 = dataServer.IndividualRandom

		            if (individualRandom2 == False)
                        goto INSN_1819048AF
                    endif

		            System.Boolean boolean = .TryGetAimDirectionPlane()

		            if (boolean == False)
                        goto INSN_1819048AF
                    endif

		            INSN_1819048AF:

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.LookRotation()

		            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.math.mul()

		            Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.AxisAngle()

		            Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.quaternion.AxisAngle()
		            System.Boolean individualRandom3 = dataServer.IndividualRandom

		            if (constant57 <= 0)
                        goto INSN_181904E6E
                    endif
		            System.Boolean individualRandom4 = dataServer.IndividualRandom

		            Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.math.mul()

		            [instruction error - managed method being called is null]
		              = quaternion6.
		            ulong local44 = 0

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (entity != 0)
		                  =  * .
		                  =  * .

		                game.SetComponentImmediate<ProjectM.TargetAoE>()

		                game.SetComponentImmediate<Unity.Transforms.Translation>()
		            endif
                    

		            Unity.Mathematics.quaternion quaternion7 = Unity.Mathematics.math.mul()
		            local4 += 1
		        endwhile
                
		        goto INSN_181904CBC
                

		        INSN_181904E6E:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast/Server
	System.Void .ctor()

		base..ctor()
		return


