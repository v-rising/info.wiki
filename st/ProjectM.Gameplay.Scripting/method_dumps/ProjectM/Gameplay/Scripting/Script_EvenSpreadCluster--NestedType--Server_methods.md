Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.EvenSpreadCluster_DataServer>()

		if (boolean != False)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server.SpawnCluster(game, self, local2) //(ServerGameManager& game, SelfServer& self, EvenSpreadCluster_DataServer dataServer)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.EvenSpreadCluster_DataServer>()

		if (boolean != False)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server.SpawnCluster(game, self, local2) //(ServerGameManager& game, SelfServer& self, EvenSpreadCluster_DataServer dataServer)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server
	static System.Void SpawnCluster(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.Gameplay.Scripting.EvenSpreadCluster_DataServer dataServer)
		ulong local3 = 0
		Unity.Mathematics.Random random = game.Random
		ulong local5 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local3 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (local3 != 0)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local3 != 0)

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (local3 == 0)

		                game.SetComponentImmediate<Unity.Transforms.Translation>()

		                if (local3 != 0)
                            goto INSN_181903E16
                        endif
		                return
		            endif
                    

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (local3 == 0)
                        goto INSN_18190456A
                    endif

		            INSN_181903E16:

		            if (constant29 == 0)
                        goto INSN_181903EBB
                    endif

		            System.Boolean boolean = game.TryGetAimDirectionPlane()

		            if (boolean == False)
                        goto INSN_181903EBB
                    endif

		            INSN_181903EBB:

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		            if ( != local5)
                        goto INSN_181904083
                    endif
		            System.UInt32 local26 = random.state
		            System.UInt32 local27 = random.state
		            System.UInt32 local28 = random.state
		            System.UInt32 local29 = random.state

		            INSN_181904083:
		            System.Single local30 =  * 0.5

		            Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.AxisAngle()

		            Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()

		            if (constant61 <= 0)
                        goto INSN_18190452E
                    endif

		            Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.math.mul()

		            [instruction error - managed method being called is null]
		            System.UInt32 local41 = random.state
		            System.UInt32 local42 = random.state
		              = quaternion6.
		            System.UInt32 local43 = random.state
		            System.UInt32 local44 = random.state
		            ulong local46 = 0

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (entity != 0)

		                if (entity != 0)
		                endif
                        
		                System.UInt32 local50 = random.state
		                System.UInt32 local51 = random.state
		                System.UInt32 local52 = random.state
		                System.UInt32 local53 = random.state
		                  =  * .
		                  =  * .

		                game.SetComponentImmediate<ProjectM.TargetAoE>()

		                game.SetComponentImmediate<Unity.Transforms.Translation>()
		            endif
                    

		            Unity.Mathematics.quaternion quaternion7 = Unity.Mathematics.math.mul()
		            local5 += 1
		        endwhile
                
		        goto INSN_181904382
                

		        INSN_18190452E:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server
	System.Void .ctor()

		base..ctor()
		return


