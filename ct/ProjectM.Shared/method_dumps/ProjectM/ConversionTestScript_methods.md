Type: ConversionTestScript


	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionTestScript
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.String name = base.name
		System.Single testValue = this.TestValue

		System.String string = System.String.Format("[{0}] Converted TestValue is: {1}", name, name) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionTestScript
	System.Void .ctor()

		base..ctor()
		return


