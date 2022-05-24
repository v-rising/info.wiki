Type: Script_Buff_SetHybridModel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient script_Buff_SetHybridModel_DataClient = new ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient()

		script_Buff_SetHybridModel_DataClient..ctor()
		ProjectM.Hybrid.HybridModelTransformComponent hybridModel = this.HybridModel

		UnityEngine.GameObject gameObject = hybridModel.gameObject
		script_Buff_SetHybridModel_DataClient.HybridModel = gameObject

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel_DataClient>(dstManager, entity, script_Buff_SetHybridModel_DataClient) //(EntityManager manager, Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetHybridModel
	System.Void .ctor()

		base..ctor()
		return


