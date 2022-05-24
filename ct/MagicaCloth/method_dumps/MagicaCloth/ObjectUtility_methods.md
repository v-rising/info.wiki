Type: ObjectUtility


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ObjectUtility
	static UnityEngine.GameObject[] PlaceRandomCubes(System.Int32 count, UnityEngine.Vector3 center, System.Single radius)
		UnityEngine.GameObject[] local3 = new UnityEngine.GameObject[count]

		if (constant7 == 0)
		endif
        
		System.Int32 3 = 3

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.CreatePrimitive(3) //(PrimitiveType type)

		UnityEngine.MeshRenderer component = gameObject.GetComponent<UnityEngine.MeshRenderer>()
		ulong local8 = 0

		component.shadowCastingMode = local8
		ulong local10 = 0

		component.receiveShadows = local10

		UnityEngine.Collider component2 = gameObject.GetComponent<UnityEngine.Collider>()
		ulong local13 = 0

		component2.enabled = local13
		ulong local14 = 0

		if (count <= 0)
            goto INSN_1836C5883
        endif

		UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(gameObject) //(T original)

		UnityEngine.Transform transform = gameObject2.transform

		UnityEngine.Vector3 insideUnitSphere = UnityEngine.Random.insideUnitSphere
		System.Single single = insideUnitSphere.z
		System.Single single2 = insideUnitSphere.y
		System.Single single3 = center.z

		transform.set_position()
		throw new System.IndexOutOfRangeException()
		local14 += 1

		INSN_1836C5883:

		UnityEngine.Object.Destroy(gameObject) //(Object obj)
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ObjectUtility
	static UnityEngine.GameObject[] PlaceRandomCubes(System.Int32 count)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		UnityEngine.GameObject[] gameObjectArray = MagicaCloth.ObjectUtility.PlaceRandomCubes()
		return gameObjectArray



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ObjectUtility
	static UnityEngine.GameObject MakeStrippedCube()

		if (constant1 == 0)
		endif
        
		System.Int32 3 = 3

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.CreatePrimitive(3) //(PrimitiveType type)

		UnityEngine.MeshRenderer component = gameObject.GetComponent<UnityEngine.MeshRenderer>()
		ulong local4 = 0

		component.shadowCastingMode = local4
		ulong local6 = 0

		component.receiveShadows = local6

		UnityEngine.Collider component2 = gameObject.GetComponent<UnityEngine.Collider>()
		ulong local9 = 0

		component2.enabled = local9
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ObjectUtility
	static UnityEngine.GameObject[] PlaceRandomGameObject(System.Int32 count, UnityEngine.Vector3 center, System.Single radius, UnityEngine.GameObject prefab)
		UnityEngine.GameObject[] local4 = new UnityEngine.GameObject[count]
		ulong local5 = 0

		if (count > 0)

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab) //(T original)

		    UnityEngine.Transform transform = gameObject.transform

		    UnityEngine.Vector3 insideUnitSphere = UnityEngine.Random.insideUnitSphere
		    System.Single single = insideUnitSphere.z
		    System.Single single2 = insideUnitSphere.y
		    System.Single single3 = center.z

		    transform.set_position()
		    throw new System.IndexOutOfRangeException()
		    local5 += 1
		endif
        
		return local4
		throw new System.NullReferenceException()


