Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local5 = random.state

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (random != 0)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (random != 0)

		            System.Boolean boolean = game.TryGetAimDirectionPlane()

		            if (boolean == False)
		            endif
                    

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (boolean == False)
                        goto INSN_181CE3D10
                    endif

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		            if ( != 0)
                        goto INSN_181CE38E4
                    endif

		            INSN_181CE38E4:
		            System.Single local19 =  * 0.5

		            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		            Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()
		            ulong local24 = 0

		            if (local2 <= 0)
                        goto INSN_181CE3CDE
                    endif

		            [instruction error - managed method being called is null]
		              = local2.

		            if ( == local24)
                        goto INSN_181CE3B3B
                    endif

		            Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()

		            [instruction error - managed method being called is null]
		              = quaternion5.

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		            System.Single single = float3.z

		            INSN_181CE3B3B:

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)

		            if (entity == 0)
                        goto INSN_181CE3CA8
                    endif

		            if (local2 == 0)
                        goto INSN_181CE3B84
                    endif

		            INSN_181CE3B84:

		            game.SetComponentImmediate<ProjectM.TargetAoE>(entity, local2) //(Entity entity, T component)

		            game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)

		            INSN_181CE3CA8:

		            Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.math.mul()
		            local24 += 1

		            INSN_181CE3CDE:

		            INSN_181CE3D10:
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff/Server
	System.Void .ctor()

		base..ctor()
		return


