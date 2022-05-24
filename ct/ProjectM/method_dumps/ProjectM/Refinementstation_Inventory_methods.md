Type: Refinementstation_Inventory


	Generated Pseudocode:

	Declaring Type: ProjectM.Refinementstation_Inventory
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.Refinementstation_Inventory
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.InventoryComponent component = base.GetComponent<ProjectM.InventoryComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Refinementstation_Inventory
	System.Void .ctor()

		base..ctor()
		return


