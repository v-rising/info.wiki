Type: RaycastJob


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RayTracerSystem/RaycastJob
	System.Void Execute(System.Int32 index)
		System.Int32 120 = 120
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]
		System.Int32 imageResolution = this.Request.ImageResolution

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 local13 = imageResolution - 1
		local13 += local7

		if ( != local8)
		    System.Int32 groupIndex = this.Request.CollisionFilter.GroupIndex
		      = .

		    Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.SphereCollider.Create()
		endif
        
		System.Int32 imageResolution2 = this.Request.ImageResolution
		System.Int32 local20 = index + 1
		System.Int32 local21 = local13 * index
		System.Int32 local22 = local20 * local13
		if (imageResolution2 >= local22) imageResolution2 = local22

		if (local21 >= imageResolution2)
            goto INSN_181A2FA2E
        endif

		if (imageResolution2 <= 0)
            goto INSN_181A2FA26
        endif
		System.Single planeHalfExtents = this.Request.PlaneHalfExtents
		  = this.
		  = planeHalfExtents * .
		  = planeHalfExtents * .
		ulong local30 = 0

		if ( != local8)
            goto INSN_181A2F159
        endif
		System.Int32 120 = 120
		  = this.

		imageResolution2.Start = local30
		  = this.
		planeHalfExtents = local29
		ulong local32 = 0
		local29 = planeHalfExtents

		imageResolution2.End = local30

		System.Boolean boolean = .CastRay(local30, local32) //(RaycastInput input, RaycastHit& closestHit)

		INSN_181A2F159:

		System.Void* unsafePtr = .GetUnsafePtr()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		  = this.

		.set_Start()
		  = this.
		local29 = planeHalfExtents

		.set_End()

		System.Boolean boolean2 = .CastCollider()
		boolean = boolean2

		UnityEngine.Color black = UnityEngine.Color.black

		if (boolean == False)
            goto INSN_181A2F8E3
        endif
		System.Int32 numDynamicBodies = this.NumDynamicBodies

		[instruction error - managed method being called is null]

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		if ( == local8)
            goto INSN_181A2F4D9
        endif
		Unity.Physics.ColliderKey empty = Unity.Physics.ColliderKey.Empty

		[instruction error - managed method being called is null]

		if (constant40 != 0)
            goto INSN_181A2F4D9
        endif
		ulong local51 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = .Bodies
		 += ColliderKey

		System.Void* unsafePtr2 = .GetUnsafePtr()

		System.UInt32 numColliderKeyBits = unsafePtr2.NumColliderKeyBits

		System.Boolean boolean3 = unsafePtr2.PopSubKey(numColliderKeyBits, local51) //(UInt32 numSubKeyBits, UInt32& subKey)

		if ( != 1)
            goto INSN_181A2F4D9
        endif

		UnityEngine.Color.RGBToHSV()

		UnityEngine.Color color = UnityEngine.Color.HSVToRGB()

		INSN_181A2F4D9:

		if ( == local8)
            goto INSN_181A2F8E3
        endif
		  = this.
		ulong local59 = 0
		ulong local60 = 0

		if ( != local59)
            goto INSN_181A2F6E6
        endif
		System.Int32 120 = 120

		unsafePtr2.Start = local60
		System.Single rayLength = this.Request.RayLength
		planeHalfExtents = rayLength
		ulong local64 = 0
		  = rayLength * .

		unsafePtr2.End = local60

		System.Boolean boolean4 = .CastRay(local60, local64) //(RaycastInput input, RaycastHit& closestHit)

		INSN_181A2F6E6:

		System.Void* unsafePtr3 = .GetUnsafePtr()
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		.set_Start()
		System.Single rayLength2 = this.Request.RayLength
		planeHalfExtents = rayLength2
		rayLength = rayLength2
		  = rayLength2 * .

		.set_End()

		System.Boolean boolean5 = .CastCollider()

		if (boolean5 == False)
            goto INSN_181A2F8E3
        endif

		[instruction error - managed method being called is null]

		INSN_181A2F8E3:

		[instruction error - managed method being called is null]
		  = boolean5.
		System.Single single = this.Request.LightDir.z

		[instruction error - managed method being called is null]
		  = single.
		planeHalfExtents = local78
		  = planeHalfExtents * .

		System.Single single2 = Unity.Mathematics.math.max(planeHalfExtents, planeHalfExtents) //(Single x, Single y)
		planeHalfExtents = single2

		System.Single single3 = Unity.Mathematics.math.min(1, planeHalfExtents) //(Single x, Single y)
		planeHalfExtents = single3

		this.Write<System.Int32>(local8) //(T value)

		this.Write<System.Int32>(local21) //(T value)

		[instruction error - managed method being called is null]

		this.Write<UnityEngine.Color>()
		System.Int32 imageResolution3 = this.Request.ImageResolution
		local8 += 1

		INSN_181A2FA26:
		local21 += 1

		INSN_181A2FA2E:

		if ( == local8)
            goto INSN_181A2FA48
        endif

		.Dispose()

		INSN_181A2FA48:

		this.EndForEachIndex()
		return


