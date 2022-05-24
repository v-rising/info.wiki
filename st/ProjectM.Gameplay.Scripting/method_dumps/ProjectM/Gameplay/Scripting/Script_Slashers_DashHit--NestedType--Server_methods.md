Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer,ProjectM.Buff> local2 = .GetComponents<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer, ProjectM.Buff>()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer>()
		System.Boolean dashReturn = component.DashReturn
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.

		if (dashReturn == False)

		    ProjectM.Age component2 = game.GetComponent<ProjectM.Age>()

		    ProjectM.LifeTime component3 = game.GetComponent<ProjectM.LifeTime>()
		    System.Single local8 =  * 0.5

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer> buffer = game.GetBuffer<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer>()

		    .Clear()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit/Server
	static System.Void OnTriggerDashHit(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer,ProjectM.Buff> components = .GetComponents<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer, ProjectM.Buff>()
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.

		.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer>()
		System.Int32 m_Length = hits.m_Length

		if (m_Length > 0)
		    ulong local8 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Int32 length = .Length

		    ProjectM.Gameplay.Scripting.SlashersHitList_DataServer item = .Item

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        ProjectM.Dead component = game.GetComponent<Unity.Transforms.Translation>()

		        if (component == 0)

		            System.Int32 int32 = .Add()

		            game.DealDamage()

		            Unity.Transforms.Translation component2 = game.GetComponent<Unity.Transforms.Translation>()
		              = component2.

		            Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer> buffer2 = game.GetBuffer<ProjectM.Gameplay.Scripting.SlashersHitList_DataServer>()

		            game.PlaySequenceOnPosition()
		        endif
                
		         += 20

		        if (component == 0)
		        endif
                

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer>()
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit/Server
	System.Void .ctor()

		base..ctor()
		return


