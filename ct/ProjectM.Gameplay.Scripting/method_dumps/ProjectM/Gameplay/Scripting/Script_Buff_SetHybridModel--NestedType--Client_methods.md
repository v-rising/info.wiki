Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient>()

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Hybrid.UseHybridModel componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Hybrid.UseHybridModel>()
		UnityEngine.GameObject hybridModel = componentData.HybridModel
		componentData2.Override = hybridModel

		Unity.Entities.EntityManagerManagedComponentExtensions.SetComponentData<ProjectM.Hybrid.UseHybridModel>()

		game.AddComponentData<ProjectM.Hybrid.UpdateHybridModel>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient>()

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Hybrid.UseHybridModel componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Hybrid.UseHybridModel>()
		UnityEngine.GameObject override = componentData2.Override
		UnityEngine.GameObject hybridModel = componentData.HybridModel

		System.Boolean boolean = UnityEngine.Object.op_Equality(override, hybridModel) //(Object x, Object y)

		if (boolean != False)
		    componentData2.Override = 0

		    Unity.Entities.EntityManagerManagedComponentExtensions.SetComponentData<ProjectM.Hybrid.UseHybridModel>()
		endif
        

		game.AddComponentData<ProjectM.Hybrid.UpdateHybridModel>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel/Client
	System.Void .ctor()

		base..ctor()
		return


