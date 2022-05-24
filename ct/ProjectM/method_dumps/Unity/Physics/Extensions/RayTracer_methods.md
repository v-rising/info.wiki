Type: RayTracer


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracer
	System.Void OnDisable()

		if (this.ExpectingResults != False)

		    [instruction error - managed method being called is null]
		    this.ExpectingResults = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracer
	System.Void Start()
		System.Int32 4 = 4

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.CreatePrimitive(4) //(PrimitiveType type)
		this.imageDisplay = gameObject
		UnityEngine.GameObject displayTarget = this.DisplayTarget
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(displayTarget, local5) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform = displayTarget.transform

		    UnityEngine.GameObject gameObject2 = base.gameObject
		else

		    UnityEngine.Transform transform2 = displayTarget.transform
		    UnityEngine.GameObject displayTarget2 = this.DisplayTarget
		endif
        

		UnityEngine.Transform transform3 = displayTarget2.transform

		transform2.parent = transform3

		UnityEngine.MeshRenderer component = transform2.GetComponent<UnityEngine.MeshRenderer>()
		ulong local19 = 0

		component.shadowCastingMode = local19
		System.Int32 imageRes = this.ImageRes
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(imageRes, imageRes) //(Int32 width, Int32 height)
		this.blasterTexture = texture2D
		UnityEngine.Texture2D blasterTexture = this.blasterTexture
		ulong local25 = 0

		blasterTexture.filterMode = local25

		UnityEngine.MeshRenderer component2 = blasterTexture.GetComponent<UnityEngine.MeshRenderer>()

		UnityEngine.Material[] materialArray = component2.GetMaterialArray()
		UnityEngine.Material local29 = materialArray[0]
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(local29) //(Material source)
		this.blasterMaterial = material

		UnityEngine.Shader shader = UnityEngine.Shader.Find("Unlit/Texture") //(String name)

		local29.shader = shader
		UnityEngine.Texture2D blasterTexture2 = this.blasterTexture

		local29.SetTexture("_MainTex", blasterTexture2) //(String name, Texture value)

		UnityEngine.MeshRenderer component3 = local29.GetComponent<UnityEngine.MeshRenderer>()
		UnityEngine.Material[] local38 = new UnityEngine.Material[1]

		if (material == 0)
            goto INSN_1825B5950
        endif

		if (local38 == 0)
            goto INSN_1825B5AAE
        endif

		INSN_1825B5950:
		local38[0] = material

		component3.SetMaterialArray(local38) //(Material[] m)
		ulong local40 = 0

		UnityEngine.Transform transform4 = component3.transform

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(1, local40) //(Single angle, Vector3 axis)

		transform4.set_localRotation()

		UnityEngine.Transform transform5 = transform4.transform

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		transform5.set_localPosition()

		UnityEngine.Transform transform6 = transform5.transform

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single2 = one.z

		transform6.set_localScale()
		return
		throw new System.NullReferenceException()

		INSN_1825B5AAE:



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracer
	System.Void Update()
		ulong local1 = 0

		UnityEngine.Transform transform = base.transform
		System.Single imagePlane = this.ImagePlane

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single = vector3.z

		if (this.ExpectingResults != False)

		    Unity.Collections.NativeStream/Reader reader = .AsReader()
		    ulong local12 = 0
		      = reader.

		    [instruction error - managed method being called is null]

		    if (reader > 0)

		        System.Int32 int32 = .BeginForEachIndex(local12) //(Int32 foreachIndex)

		        [instruction error - managed method being called is null]

		        if (int32 > 0)

		            System.Int32 int322 = .Read<System.Int32>()

		            System.Int32 int323 = .Read<System.Int32>()

		            UnityEngine.Color color = .Read<UnityEngine.Color>()
		            UnityEngine.Texture2D blasterTexture = this.blasterTexture

		            blasterTexture.SetPixel()

		            [instruction error - managed method being called is null]
		        endif
                

		        [instruction error - managed method being called is null]
		        local12 += 1

		        [instruction error - managed method being called is null]
		    endif
            
		    UnityEngine.Texture2D blasterTexture2 = this.blasterTexture

		    blasterTexture2.Apply()

		    [instruction error - managed method being called is null]
		    this.ExpectingResults = local12
		endif
        
		Unity.Entities.World DefaultGameObjectInjectionWorld = Unity.Entities.World.<DefaultGameObjectInjectionWorld>k__BackingField

		Unity.Physics.Extensions.RayTracerSystem existingSystem = DefaultGameObjectInjectionWorld.GetExistingSystem<Unity.Physics.Extensions.RayTracerSystem>()

		if (existingSystem == 0)
            goto INSN_1825B625B
        endif

		if (existingSystem.m_Requests <= 0)
            goto INSN_1825B625B
        endif

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("Directional Light") //(String name)
		ulong local36 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, local36) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1825B5F3E
        endif

		UnityEngine.Transform transform2 = gameObject.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector32.z

		INSN_1825B5F3E:

		UnityEngine.Transform transform3 = base.transform

		UnityEngine.Quaternion rotation2 = .rotation

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector33.z

		UnityEngine.Transform transform4 = base.transform

		UnityEngine.Quaternion rotation3 = .rotation

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector34.z

		UnityEngine.Transform transform5 = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single5 = position.z

		[instruction error - managed method being called is null]
		  = single5.

		[instruction error - managed method being called is null]
		  = single5.

		[instruction error - managed method being called is null]
		  = single5.

		[instruction error - managed method being called is null]
		  = single5.

		[instruction error - managed method being called is null]
		  = single2.
		  = .
		ulong local83 = 0
		System.Int32 5 = 5
		System.Int32 2 = 2

		..ctor(5, 2) //(Int32 foreachCount, Allocator allocator)
		System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayRequest> m_Requests = existingSystem.m_Requests

		m_Requests.Add()
		System.Collections.Generic.List`1<Unity.Physics.Extensions.RayTracerSystem/RayResult> m_Results = existingSystem.m_Results

		m_Results.Add(local83) //(T item)
		this.lastResults = local83
		this.ExpectingResults = True

		INSN_1825B625B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracer
	System.Void .ctor()
		this.ImagePlane = 10
		this.RayLength = 100
		this.AmbientLight = 0.2
		this.ImageRes = 100
		this.planeHalfExtents = 5

		base..ctor()
		return


