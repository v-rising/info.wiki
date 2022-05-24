Type: GameObjectLookupConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GameObjectLookupConversionSystem
	System.Void OnUpdate()
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity> gameObjectToConversionEntity = this.GameObjectToConversionEntity

		gameObjectToConversionEntity.Clear()

		this.AddConversionEntities<UnityEngine.Transform>()

		this.AddConversionEntities<UnityEngine.RectTransform>()
		this.Initialized = True
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit()
		local2[1] = componentType2

		[instruction error - managed method being called is null]

		UnityEngine.Transform[] transformArray = Unity.Entities.EntityQueryExtensionsForComponentArray.ToComponentArray<UnityEngine.Transform>()
		System.Int32 length = transformArray.Length

		if (length == 0)
		else
		    UnityEngine.Transform local14 = transformArray[0]

		    UnityEngine.GameObject gameObject = local14.gameObject
		endif
        
		this.Terrain = gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameObjectLookupConversionSystem
	System.Void AddConversionEntities()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[0]
		ulong local4 = 0

		System.Type local5 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local6 = 0

		Unity.Entities.ComponentType local7 = Unity.Entities.ComponentType.op_Implicit(local5) //(Type type)
		local3[0] = local7
		ulong local8 = 0

		[instruction error - managed method being called is null]
		ulong local10 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local11 = .ToEntityArray()
		System.Int32 local13 = local11.m_Length



	Generated Pseudocode:

	Declaring Type: ProjectM.GameObjectLookupConversionSystem
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity>()

		dictionary..ctor()
		this.GameObjectToConversionEntity = dictionary
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> dictionary2 = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>()

		dictionary2..ctor()
		this.DstEntityToGameObject = dictionary2

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameObjectLookupConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


