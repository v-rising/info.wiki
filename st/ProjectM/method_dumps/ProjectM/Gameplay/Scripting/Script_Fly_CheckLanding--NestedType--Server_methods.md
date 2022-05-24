Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Fly_CheckLanding/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)

		ProjectM.Gameplay.Scripting.Script_Fly_CheckLanding_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Fly_CheckLanding_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component2 = game.GetComponent<Unity.Transforms.Translation>()
		  = component2.

		ProjectM.CollisionRadius component3 = game.GetComponent<ProjectM.CollisionRadius>(owner) //(Entity entity)
		ulong local8 = 0

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		System.Single height2 = ProjectM.Physics.Raycasting.GetHeight()
		ulong local13 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		if (entitiesInRay == 0)

		    Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay2 = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		    if (entitiesInRay2 == 0)

		        Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay3 = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		        if (entitiesInRay3 == 0)

		            Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay4 = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		            if (entitiesInRay4 == 0)

		                Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> entitiesInRay5 = ProjectM.Scripting.Game/Physics.GetEntitiesInRay()

		                if (entitiesInRay5 == 0)

		                    game.CreateGameplayEvent()
		                else
		                    ulong local31 = 0

		                    game.CreateScrollingCombatText()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Fly_CheckLanding/Server
	System.Void .ctor()

		base..ctor()
		return


