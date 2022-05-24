Type: FixGlobalVersionOverflowSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.FixGlobalVersionOverflowSystem
	System.Void OnUpdate()

		System.UInt32 globalSystemVersion = base.GlobalSystemVersion

		Unity.Entities.World world = base.World
		System.String Name = world.<Name>k__BackingField

		System.UInt32 globalSystemVersion2 = base.GlobalSystemVersion

		System.String string = System.String.Format("Fixing global system version overflow in world: {0} GlobalSystemVersion: {1}", Name, globalSystemVersion2) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.CompleteAllJobs()

		Unity.Entities.World world2 = base.World
		System.Int32 1 = 1

		UnsafeEntityManagerUtility.SetGlobalSystemVersion(world2, 1) //(World world, UInt32 version)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.EntityManager.ResetGlobalVersion(entityManager2) //(EntityManager entityManager)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FixGlobalVersionOverflowSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FixGlobalVersionOverflowSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


