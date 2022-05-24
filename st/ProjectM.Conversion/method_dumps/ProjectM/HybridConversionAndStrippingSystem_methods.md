Type: HybridConversionAndStrippingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridConversionAndStrippingSystem
	System.Void RemoveComponents()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridConversionAndStrippingSystem
	System.Void OnUpdate()

		this.RemoveComponents<UnityEngine.BoxCollider>()

		this.RemoveComponents<UnityEngine.SphereCollider>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridConversionAndStrippingSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridConversionAndStrippingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


