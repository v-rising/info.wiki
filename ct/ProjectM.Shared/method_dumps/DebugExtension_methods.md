Type: DebugExtension


	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugPoint(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single scale, System.Single duration, System.Boolean depthTest)

		System.Boolean boolean = UnityEngine.Color.op_Equality()

		if (boolean != False)

		    UnityEngine.Color white = UnityEngine.Color.white
		else
		endif
        

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single local12 = scale * 0.5
		duration = scale

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		duration = scale
		duration = scale

		UnityEngine.Debug.DrawRay()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Vector3 right2 = UnityEngine.Vector3.right
		scale = duration
		duration = scale

		UnityEngine.Debug.DrawRay()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single = forward2.z
		scale = duration
		duration = scale

		UnityEngine.Debug.DrawRay()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugPoint(UnityEngine.Vector3 position, System.Single scale, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugBounds(UnityEngine.Bounds bounds, UnityEngine.Color color, System.Single duration, System.Boolean depthTest)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local16 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		ulong local21 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		ulong local25 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugBounds(UnityEngine.Bounds bounds, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugLocalCube(UnityEngine.Transform transform, UnityEngine.Vector3 size, UnityEngine.Color color, UnityEngine.Vector3 center, System.Single duration, System.Boolean depthTest)
		System.Single single = size.z
		System.Single single2 = center.z

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single3 = vector3.z
		System.Single single4 = size.z
		System.Single single5 = center.z

		UnityEngine.Vector3 vector32 = .TransformPoint()
		System.Single single6 = vector32.z
		System.Single single7 = size.z
		System.Single single8 = center.z
		single4 = single

		UnityEngine.Vector3 vector33 = .TransformPoint()
		single4 = single
		System.Single single9 = vector33.z
		System.Single single10 = size.z
		System.Single single11 = center.z
		single4 = single8
		single = single8

		UnityEngine.Vector3 vector34 = .TransformPoint()
		single4 = single
		System.Single single12 = vector34.z
		System.Single single13 = size.z
		System.Single single14 = center.z
		single4 = single11
		single = single11

		UnityEngine.Vector3 vector35 = .TransformPoint()
		single4 = single
		System.Single single15 = vector35.z
		System.Single single16 = size.z
		System.Single single17 = center.z
		single4 = single14
		single = single14

		UnityEngine.Vector3 vector36 = .TransformPoint()
		single4 = single17
		single = single17
		System.Single single18 = size.z
		System.Single single19 = center.z
		single4 = single17
		single = single17

		UnityEngine.Vector3 vector37 = .TransformPoint()
		single4 = single
		System.Single single20 = size.z
		System.Single single21 = center.z
		single4 = single19
		single = single19

		UnityEngine.Vector3 vector38 = .TransformPoint()
		System.Single single22 = vector38.z
		ulong local46 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		ulong local59 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugLocalCube(UnityEngine.Transform transform, UnityEngine.Vector3 size, UnityEngine.Vector3 center, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugLocalCube(UnityEngine.Matrix4x4 space, UnityEngine.Vector3 size, UnityEngine.Color color, UnityEngine.Vector3 center, System.Single duration, System.Boolean depthTest)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Color.op_Equality()

		if (boolean != False)

		    UnityEngine.Color white = UnityEngine.Color.white
		else
		endif
        
		System.Single single = color.b
		System.Single single2 = center.z

		UnityEngine.Vector3 vector3 = .MultiplyPoint3x4()
		System.Single single3 = vector3.z
		System.Single single4 = color.b
		System.Single single5 = center.z

		UnityEngine.Vector3 vector32 = .MultiplyPoint3x4()
		System.Single single6 = vector32.z
		System.Single single7 = color.b
		System.Single single8 = center.z

		UnityEngine.Vector3 vector33 = .MultiplyPoint3x4()
		System.Single single9 = vector33.z
		System.Single single10 = color.b
		System.Single single11 = center.z
		single5 = single8
		single5 = single8

		UnityEngine.Vector3 vector34 = .MultiplyPoint3x4()
		System.Single single12 = vector34.z
		System.Single single13 = color.b
		System.Single single14 = center.z
		single5 = single11
		single5 = single11

		UnityEngine.Vector3 vector35 = .MultiplyPoint3x4()
		single13 = single5
		System.Single single15 = vector35.z
		System.Single single16 = color.b
		System.Single single17 = center.z
		single5 = single14
		single5 = single14

		UnityEngine.Vector3 vector36 = .MultiplyPoint3x4()
		single16 = single17
		single5 = single17
		System.Single single18 = vector36.z
		System.Single single19 = color.b
		  = single19.
		single5 = single17
		single5 = single17

		UnityEngine.Vector3 vector37 = .MultiplyPoint3x4()
		single16 = single5
		System.Single single20 = color.b
		  = single20.
		single5 = single19
		single5 = single19

		UnityEngine.Vector3 vector38 = .MultiplyPoint3x4()
		System.Single single21 = vector38.z

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		ulong local66 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugLocalCube(UnityEngine.Matrix4x4 space, UnityEngine.Vector3 size, UnityEngine.Vector3 center, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCircle(UnityEngine.Vector3 position, UnityEngine.Vector3 up, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)
		ulong local6 = 0

		UnityEngine.Vector3 normalized = .normalized
		System.Single single = normalized.z
		ulong local10 = 0
		ulong local11 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single3 = normalized2.z
		ulong local20 = 0
		ulong local22 = 0

		.set_Item(local22, single) //(Int32 index, Single value)
		System.Int32 1 = 1

		.set_Item(1, single) //(Int32 index, Single value)
		System.Int32 2 = 2
		single = single3

		.set_Item(2, single) //(Int32 index, Single value)
		System.Int32 4 = 4

		.set_Item(4, single) //(Int32 index, Single value)
		System.Int32 5 = 5

		.set_Item(5, single) //(Int32 index, Single value)
		System.Int32 6 = 6

		.set_Item(6, single) //(Int32 index, Single value)
		System.Int32 8 = 8

		.set_Item(8, single) //(Int32 index, Single value)
		System.Int32 9 = 9

		.set_Item(9, single) //(Int32 index, Single value)
		System.Int32 10 = 10

		.set_Item(10, single2) //(Int32 index, Single value)
		ulong local33 = 0

		UnityEngine.Vector3 vector33 = .MultiplyPoint3x4(local20) //(Vector3 point)
		System.Single single4 = vector33.z
		System.Single single5 = position.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Color.op_Equality()

		if (boolean != False)

		    UnityEngine.Color white = UnityEngine.Color.white
		else
		endif
        
		System.Single single6 = position.z
		single4 = single
		single4 = single

		UnityEngine.Vector3 vector34 = .MultiplyPoint3x4(local20) //(Vector3 point)
		System.Single single7 = vector34.z

		UnityEngine.Debug.DrawLine()
		local11 += 4
		single4 = single7
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugStar(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest, System.Int32 numOfLines)

		System.Boolean boolean = UnityEngine.Color.op_Equality()

		if (boolean != False)

		    UnityEngine.Color white = UnityEngine.Color.white
		else
		endif
        
		ulong local12 = 0
		ulong local13 = 0

		if ( <= 0)
            goto INSN_183B5933C
        endif
		System.Single single = position.z

		UnityEngine.Debug.DrawLine()
		local12 += 1

		INSN_183B5933C:
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCapsule2D(UnityEngine.Vector3 start, UnityEngine.Vector3 end, UnityEngine.Color color, System.Single radius)

		UnityEngine.Vector3 normalized = .normalized

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized2 = .normalized

		UnityEngine.Debug.DrawLine()
		System.Single single = end.z

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCircle(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCircle(UnityEngine.Vector3 position, UnityEngine.Vector3 up, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCircle(UnityEngine.Vector3 position, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugWireSphere(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)
		ulong local5 = 0
		System.Single single = position.z
		ulong local7 = 0
		System.Single single2 = position.z
		ulong local9 = 0

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		 += 1
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugWireSphere(UnityEngine.Vector3 position, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCylinder(UnityEngine.Vector3 start, UnityEngine.Vector3 end, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)
		System.Single single = end.z

		UnityEngine.Vector3 normalized = .normalized
		ulong local12 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		System.Single single3 = vector32.z

		UnityEngine.Vector3 normalized2 = single2.normalized
		System.Single single4 = start.z

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		System.Single single5 = end.z

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCylinder(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCone(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, UnityEngine.Color color, System.Single angle, System.Single duration, System.Boolean depthTest)
		ulong local6 = 0

		System.Single magnitude = direction.magnitude
		System.Single single = direction.z
		ulong local11 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		System.Single single3 = vector32.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single4 = normalized.z

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single local22 = angle / 90
		System.Single single5 = normalized2.z
		direction.z = single5

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp()
		System.Single single6 = direction.z
		single6 = angle
		System.Single single7 = position.z
		angle = local22
		single6 = magnitude

		..ctor()
		System.Single single8 = position.z

		..ctor()

		System.Boolean boolean = .Raycast()

		UnityEngine.Vector3 normalized3 = .normalized
		System.Single single9 = normalized3.z
		System.Single single10 = position.z

		UnityEngine.Debug.DrawRay()

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp()
		System.Single single11 = vector34.z

		UnityEngine.Vector3 normalized4 = .normalized
		System.Single single12 = normalized4.z
		System.Single single13 = position.z

		UnityEngine.Debug.DrawRay()

		UnityEngine.Vector3 vector35 = UnityEngine.Vector3.Slerp()
		System.Single single14 = vector35.z

		UnityEngine.Vector3 normalized5 = .normalized
		System.Single single15 = normalized5.z
		System.Single single16 = position.z

		UnityEngine.Debug.DrawRay()

		UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Slerp()
		System.Single single17 = vector36.z

		UnityEngine.Vector3 normalized6 = .normalized
		System.Single single18 = normalized6.z
		System.Single single19 = position.z

		UnityEngine.Debug.DrawRay()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCone2d(Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, UnityEngine.Color color, System.Single angle, System.Single duration, System.Boolean depthTest)

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		System.Single local12 =  * 0.5

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis()
		System.Single single2 = direction.z

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z

		[instruction error - managed method being called is null]
		  = single3.

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		System.Single local22 =  * 0.5
		System.Single single4 = up2.z
		local12 = local22

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()
		System.Single single5 = direction.z

		[instruction error - managed method being called is null]
		  = single5.

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		ulong local30 = 0
		System.Single single6 = vector32.z

		[instruction error - managed method being called is null]
		  = single6.

		..ctor(16, local30) //(Int32 initialCapacity, Allocator allocator)
		System.Single single7 = position.z

		.Add()

		if (local22 > local22)
		    System.Single single8 = position.z
		    ulong local34 = 0

		    UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		    local12 = local22
		    System.Single single9 = up3.z

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.AngleAxis(single7, local34) //(Single angle, Vector3 axis)
		    System.Single single10 = direction.z

		    [instruction error - managed method being called is null]
		      = single10.

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single11 = vector33.z

		    [instruction error - managed method being called is null]
		      = single11.
		    radius = single7
		    local12 = single7
		    single11 = radius

		    .Add()

		    if (local22 <= local22)
		    endif
            
		    System.Single single12 = position.z
		    single7 = local12

		    .Add()
		    System.Single single13 = position.z

		    [instruction error - managed method being called is null]
		      = single13.

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .
		    ulong local51 = 0

		    UnityEngine.Debug.DrawLine()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_183B563FC
            endif

		    T item2 = .Item
		      = .

		    [instruction error - managed method being called is null]
		    local51 += 1
		      = .

		    T item3 = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    UnityEngine.Debug.DrawLine()

		    System.Int32 length2 = .Length

		    INSN_183B563FC:
		    System.Single single14 = position.z

		    [instruction error - managed method being called is null]
		      = single14.

		    System.Int32 length3 = .Length
		    System.Int32 local61 = length3 - 1

		    T item4 = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    UnityEngine.Debug.DrawLine()

		    .Dispose()
		    return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCone(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, System.Single angle, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCone(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single angle, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCone(UnityEngine.Vector3 position, System.Single angle, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugArrow(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, UnityEngine.Color color, System.Single duration, System.Boolean depthTest)
		System.Single single = direction.z
		System.Single single2 = position.z

		UnityEngine.Debug.DrawRay()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugLineArrow(UnityEngine.Vector3 from, UnityEngine.Vector3 to, UnityEngine.Color color, System.Single duration, System.Boolean depthTest, System.Single size, System.Int32 cones)
		System.Single single = to.z
		System.Single single2 = from.z

		UnityEngine.Debug.DrawLine()
		System.Single single3 = to.z
		System.Single single4 = from.z

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugArrow(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCapsule(UnityEngine.Vector3 start, UnityEngine.Vector3 end, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)
		System.Single single = end.z

		UnityEngine.Vector3 normalized = .normalized
		radius = single
		ulong local11 = 0
		ulong local12 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single3 = normalized2.z
		radius = single
		radius = single
		System.Single single4 = end.z
		single = single3
		single3 = radius
		System.Single single5 = start.z
		radius = single3

		System.Single magnitude = .magnitude
		radius = magnitude
		ulong local26 = 0

		System.Single single6 = UnityEngine.Mathf.Max(local26, radius) //(Single a, Single b)
		System.Single single7 = start.z
		System.Single single8 = end.z
		single = radius
		single6 = single
		System.Single single9 = start.z
		single6 = radius
		single = single6

		UnityEngine.Vector3 normalized3 = .normalized
		System.Single single10 = normalized3.z
		System.Single single11 = end.z
		radius = single9
		single = single9

		UnityEngine.Vector3 normalized4 = .normalized
		System.Single single12 = normalized4.z
		ulong local38 = 0
		single11 = single9
		radius = single9
		single11 = single10
		radius = single11
		radius = single12

		UnityEngine.Debug.DrawLine()
		single3 = single9
		single12 = single9
		single10 = single8
		radius = single11

		UnityEngine.Debug.DrawLine()
		single3 = single10
		single3 = single9
		single3 = single8
		radius = single11
		single12 = single11

		UnityEngine.Debug.DrawLine()
		single9 = single10
		single3 = single9
		single9 = single8
		radius = single11
		single12 = single11

		UnityEngine.Debug.DrawLine()
		System.Single local39 = single / 25
		single3 = local39

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp()
		radius = single9
		single12 = single9
		radius = single10
		System.Single local42 = single / 25
		single3 = local42

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp()
		radius = single9
		single12 = single9
		radius = single10

		UnityEngine.Debug.DrawLine()
		single3 = local39

		UnityEngine.Vector3 vector35 = UnityEngine.Vector3.Slerp()
		single2 = single9
		radius = single3
		radius = single10
		single3 = local42

		UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Slerp()
		single12 = single9
		single3 = single9
		radius = single3
		radius = single10

		UnityEngine.Debug.DrawLine()
		single9 = radius
		single3 = local39

		UnityEngine.Vector3 vector37 = UnityEngine.Vector3.Slerp()
		single2 = single9
		single9 = single3
		single9 = single10
		single9 = radius
		single3 = local42

		UnityEngine.Vector3 vector38 = UnityEngine.Vector3.Slerp()
		single12 = single9
		single3 = single9
		single9 = single3
		single9 = single10

		UnityEngine.Debug.DrawLine()
		single9 = radius
		single3 = local39

		UnityEngine.Vector3 vector39 = UnityEngine.Vector3.Slerp()
		single2 = single9
		single9 = single3
		single9 = single10
		single9 = radius
		single3 = local42

		UnityEngine.Vector3 vector310 = UnityEngine.Vector3.Slerp()
		single12 = single9
		single3 = single9
		single9 = single3
		single9 = single10

		UnityEngine.Debug.DrawLine()
		single3 = local39

		UnityEngine.Vector3 vector311 = UnityEngine.Vector3.Slerp()
		single2 = single11
		single9 = single3
		single3 = local42

		UnityEngine.Vector3 vector312 = UnityEngine.Vector3.Slerp()
		single12 = single11
		single9 = single3

		UnityEngine.Debug.DrawLine()
		single3 = local39

		UnityEngine.Vector3 vector313 = UnityEngine.Vector3.Slerp()
		single2 = single11
		radius = single3
		single3 = local42

		UnityEngine.Vector3 vector314 = UnityEngine.Vector3.Slerp()
		single12 = single11
		radius = single3

		UnityEngine.Debug.DrawLine()
		single3 = local39

		UnityEngine.Vector3 vector315 = UnityEngine.Vector3.Slerp()
		single2 = single11
		single9 = single3
		single3 = local42

		UnityEngine.Vector3 vector316 = UnityEngine.Vector3.Slerp()
		single12 = single11
		single9 = single3

		UnityEngine.Debug.DrawLine()
		single3 = local39



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawThickLine(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single width, UnityEngine.Color color, System.Single duration, System.Boolean depthTest, DebugExtension/ThickLineStyle style)
		System.Single single = start.z
		ulong local10 = 0

		DebugExtension.CalculateThickLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void CalculateThickLine(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single width, DebugExtension/ThickLineStyle style, UnityEngine.Vector3& line1Point1, UnityEngine.Vector3& line1Point2, UnityEngine.Vector3& line2Point1, UnityEngine.Vector3& line2Point2)
		System.Int32 local8 = style.value__
		System.Single single = start.z
		start.z = single
		System.Single single2 = end.z
		start.z = single2
		System.Single single3 = start.z

		[instruction error - managed method being called is null]
		ulong local15 = 0
		  = single3.
		  = width * .

		if (width > 1.1754943508222875E-38)
		else
		endif
        

		[instruction error - managed method being called is null]
		System.Single local19 = width * 0.5
		System.Single local20 =  * -1
		width = local19

		if (local8 == 0)
            goto INSN_183B533A1
        endif

		if (local8 != 1)
            goto INSN_183B534BE
        endif
		local20 = width
		local20 = width

		INSN_183B533A1:
		local20 = local26
		local20 = local26
		local20 = width
		System.Single single4 = end.z
		local20 = width
		return

		INSN_183B534BE:
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugCapsule(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single radius, System.Single duration, System.Boolean depthTest)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugSquare(Unity.Mathematics.float3 worldPos, UnityEngine.Color color, System.Single radius, System.Single duration, System.Boolean depthTest)
		System.Single single = worldPos.z

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.
		ulong local9 = 0

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugTile(Unity.Mathematics.int2 worldTile, System.Single y, UnityEngine.Color color, System.Single duration, System.Boolean depthTest)

		if (constant1 == 0)
		endif
        

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(worldTile) //(int2 tile)

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		System.Single single2 = float32.z

		Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()
		System.Single single3 = float33.z

		Unity.Mathematics.float3 float34 = Float2Extensions.Float3FromXz()
		System.Single single4 = float34.z

		[instruction error - managed method being called is null]
		System.Single single5 = float34.z

		[instruction error - managed method being called is null]
		System.Single single6 = float34.z
		ulong local24 = 0

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		System.Single single7 = float34.z

		[instruction error - managed method being called is null]
		System.Single single8 = float34.z

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single8.

		[instruction error - managed method being called is null]
		  = single8.

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single8.

		[instruction error - managed method being called is null]
		  = single8.

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DebugBoundsMinMax(ProjectM.BoundsMinMax bounds, System.Single y, UnityEngine.Color color, System.Single duration, System.Boolean depthTest)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float2 float22 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float3 float34 = Float2Extensions.Float3FromXz()

		[instruction error - managed method being called is null]
		System.Single single = float34.z

		[instruction error - managed method being called is null]
		ulong local25 = 0

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single single2 = float34.z

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single2.

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		  = single2.

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawPoint(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single scale)

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single local8 = scale * 0.5
		ulong local11 = 0

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		UnityEngine.Gizmos.DrawRay(position, local11) //(Vector3 from, Vector3 direction)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		ulong local19 = 0

		UnityEngine.Vector3 right2 = UnityEngine.Vector3.right

		UnityEngine.Gizmos.DrawRay(position, local19) //(Vector3 from, Vector3 direction)

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		ulong local27 = 0

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single = forward2.z

		UnityEngine.Gizmos.DrawRay(position, local27) //(Vector3 from, Vector3 direction)

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawPoint(UnityEngine.Vector3 position, System.Single scale)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawBounds(UnityEngine.Bounds bounds, UnityEngine.Color color)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawBounds(UnityEngine.Bounds bounds)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawBoundsMinMax(ProjectM.BoundsMinMax bounds, System.Single y, UnityEngine.Color color)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float2 float22 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float3 float34 = Float2Extensions.Float3FromXz()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single single = color.b

		UnityEngine.Gizmos.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Gizmos.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Gizmos.DrawLine()

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawLocalCube(UnityEngine.Transform transform, UnityEngine.Vector3 size, UnityEngine.Color color, UnityEngine.Vector3 center)

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		System.Single single = color.b
		System.Single single2 = center.z

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single3 = color.b
		System.Single single4 = center.z

		UnityEngine.Vector3 vector32 = .TransformPoint()
		System.Single single5 = vector32.z
		System.Single single6 = color.b
		System.Single single7 = center.z
		single3 = single

		UnityEngine.Vector3 vector33 = .TransformPoint()
		single3 = single
		System.Single single8 = vector33.z
		System.Single single9 = color.b
		System.Single single10 = center.z
		single3 = single7
		single = single7

		UnityEngine.Vector3 vector34 = .TransformPoint()
		single3 = single
		System.Single single11 = vector34.z
		System.Single single12 = color.b
		System.Single single13 = center.z
		single3 = single10
		single = single10

		UnityEngine.Vector3 vector35 = .TransformPoint()
		single3 = single
		System.Single single14 = vector35.z
		System.Single single15 = color.b
		System.Single single16 = center.z
		single3 = single13
		single = single13

		UnityEngine.Vector3 vector36 = .TransformPoint()
		single3 = single16
		single = single16
		System.Single single17 = vector36.z
		System.Single single18 = color.b
		System.Single single19 = center.z
		single3 = single16
		single = single16

		UnityEngine.Vector3 vector37 = .TransformPoint()
		single3 = single
		System.Single single20 = vector37.z
		System.Single single21 = color.b
		  = single21.
		single3 = single19
		single = single19

		UnityEngine.Vector3 vector38 = .TransformPoint()
		System.Single single22 = vector38.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawLocalCube(UnityEngine.Transform transform, UnityEngine.Vector3 size, UnityEngine.Vector3 center)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawLocalCube(UnityEngine.Matrix4x4 space, UnityEngine.Vector3 size, UnityEngine.Color color, UnityEngine.Vector3 center)

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		System.Single single = size.z
		System.Single single2 = color.b

		UnityEngine.Vector3 vector3 = .MultiplyPoint3x4()
		System.Single single3 = size.z
		System.Single single4 = color.b

		UnityEngine.Vector3 vector32 = .MultiplyPoint3x4()
		System.Single single5 = size.z
		System.Single single6 = color.b

		UnityEngine.Vector3 vector33 = .MultiplyPoint3x4()
		System.Single single7 = vector33.z
		System.Single single8 = size.z
		System.Single single9 = color.b
		single4 = single6
		single4 = single6

		UnityEngine.Vector3 vector34 = .MultiplyPoint3x4()
		System.Single single10 = vector34.z
		System.Single single11 = size.z
		System.Single single12 = color.b
		single4 = single9
		single4 = single9

		UnityEngine.Vector3 vector35 = .MultiplyPoint3x4()
		single11 = single4
		System.Single single13 = vector35.z
		System.Single single14 = size.z
		System.Single single15 = color.b
		single4 = single12
		single4 = single12

		UnityEngine.Vector3 vector36 = .MultiplyPoint3x4()
		single14 = single15
		single4 = single15
		System.Single single16 = vector36.z
		System.Single single17 = size.z
		System.Single single18 = color.b
		single4 = single15
		single4 = single15

		UnityEngine.Vector3 vector37 = .MultiplyPoint3x4()
		single14 = single4
		System.Single single19 = vector37.z
		System.Single single20 = size.z
		System.Single single21 = color.b
		single4 = single18
		single4 = single18

		UnityEngine.Vector3 vector38 = .MultiplyPoint3x4()
		System.Single single22 = vector38.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawLocalCube(UnityEngine.Matrix4x4 space, UnityEngine.Vector3 size, UnityEngine.Vector3 center)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCircle(UnityEngine.Vector3 position, UnityEngine.Vector3 up, UnityEngine.Color color, System.Single radius)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		System.Single single2 = up.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		else
		endif
        

		UnityEngine.Vector3 normalized = .normalized
		System.Single single3 = normalized.z
		ulong local18 = 0
		ulong local19 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single4 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single5 = normalized2.z
		ulong local30 = 0

		.set_Item(local30, single3) //(Int32 index, Single value)
		System.Int32 1 = 1

		.set_Item(1, single3) //(Int32 index, Single value)
		System.Int32 2 = 2
		single3 = single5

		.set_Item(2, single3) //(Int32 index, Single value)
		System.Int32 4 = 4

		.set_Item(4, single3) //(Int32 index, Single value)
		System.Int32 5 = 5

		.set_Item(5, single3) //(Int32 index, Single value)
		System.Int32 6 = 6

		.set_Item(6, single3) //(Int32 index, Single value)
		System.Int32 8 = 8

		.set_Item(8, single3) //(Int32 index, Single value)
		System.Int32 9 = 9

		.set_Item(9, single3) //(Int32 index, Single value)
		System.Int32 10 = 10

		.set_Item(10, single4) //(Int32 index, Single value)
		ulong local41 = 0

		UnityEngine.Vector3 vector33 = .MultiplyPoint3x4()
		System.Single single6 = vector33.z
		System.Single single7 = position.z

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		UnityEngine.Color color = UnityEngine.Gizmos.color
		ulong local51 = 0

		System.Boolean boolean2 = UnityEngine.Color.op_Equality()

		if (boolean2 == False)
            goto INSN_183B5BB54
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_183B5BB54:
		ulong local56 = 0

		UnityEngine.Gizmos.set_color()
		System.Single single8 = position.z

		UnityEngine.Vector3 vector34 = .MultiplyPoint3x4(local56) //(Vector3 point)
		System.Single single9 = vector34.z

		UnityEngine.Gizmos.DrawLine()
		local19 += 4
		single6 = single9

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCircle(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single radius)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCircle(UnityEngine.Vector3 position, UnityEngine.Vector3 up, System.Single radius)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCircle(UnityEngine.Vector3 position, System.Single radius)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCylinder(UnityEngine.Vector3 start, UnityEngine.Vector3 end, UnityEngine.Color color, System.Single radius)

		UnityEngine.Vector3 normalized = start.normalized

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized2 = single.normalized

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.DrawLine()
		System.Single single2 = end.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCylinder(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single radius)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCone(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, UnityEngine.Color color, System.Single angle)
		ulong local6 = 0

		System.Single magnitude = direction.magnitude
		System.Single single = direction.z
		ulong local9 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		System.Single single3 = vector32.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single4 = normalized.z

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single local20 = angle / 90
		System.Single single5 = normalized2.z
		direction.z = single5

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp()
		System.Single single6 = direction.z
		single6 = angle
		System.Single single7 = position.z
		angle = local20
		single6 = single

		single5..ctor()
		System.Single single8 = position.z

		single5..ctor()

		System.Boolean boolean = single5.Raycast()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 normalized3 = single5.normalized
		System.Single single9 = normalized3.z
		System.Single single10 = position.z

		UnityEngine.Gizmos.DrawRay()

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp()
		System.Single single11 = vector34.z

		UnityEngine.Vector3 normalized4 = .normalized
		System.Single single12 = normalized4.z
		local20 = single2
		System.Single single13 = position.z

		UnityEngine.Gizmos.DrawRay()
		single12 = single

		UnityEngine.Vector3 vector35 = UnityEngine.Vector3.Slerp()
		System.Single single14 = vector35.z

		UnityEngine.Vector3 normalized5 = .normalized
		System.Single single15 = normalized5.z
		local20 = single12
		single2 = single12
		System.Single single16 = position.z

		UnityEngine.Gizmos.DrawRay()
		single15 = single

		UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Slerp()
		System.Single single17 = vector36.z

		UnityEngine.Vector3 normalized6 = .normalized
		System.Single single18 = normalized6.z
		local20 = single15
		single2 = single15
		System.Single single19 = position.z

		UnityEngine.Gizmos.DrawRay()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCone(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, System.Single angle)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCone(UnityEngine.Vector3 position, UnityEngine.Color color, System.Single angle)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCone(UnityEngine.Vector3 position, System.Single angle)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawArrow(UnityEngine.Vector3 position, UnityEngine.Vector3 direction, UnityEngine.Color color)

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		System.Single single = direction.z
		System.Single single2 = position.z

		UnityEngine.Gizmos.DrawRay()

		UnityEngine.Gizmos.set_color()
		return



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawArrow(UnityEngine.Vector3 position, UnityEngine.Vector3 direction)



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCapsule(UnityEngine.Vector3 start, UnityEngine.Vector3 end, UnityEngine.Color color, System.Single radius)
		System.Single single = start.z
		System.Single single2 = end.z

		UnityEngine.Vector3 normalized = start.normalized
		System.Single single3 = normalized.z
		ulong local9 = 0
		radius = single2
		single3 = radius
		ulong local10 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp(start, end, single2) //(Vector3 a, Vector3 b, Single t)
		System.Single single4 = vector3.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross(start, local9) //(Vector3 lhs, Vector3 rhs)

		UnityEngine.Vector3 normalized2 = start.normalized
		System.Single single5 = normalized2.z
		single2 = single3

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		System.Single single6 = end.z
		System.Single single7 = start.z

		System.Single magnitude = start.magnitude
		ulong local27 = 0

		System.Single single8 = UnityEngine.Mathf.Max(local27, magnitude) //(Single a, Single b)
		System.Single single9 = start.z
		System.Single single10 = end.z
		single2 = magnitude
		System.Single single11 = start.z

		UnityEngine.Vector3 normalized3 = start.normalized
		System.Single single12 = normalized3.z
		System.Single single13 = end.z
		magnitude = single11
		magnitude = single11

		UnityEngine.Vector3 normalized4 = start.normalized
		System.Single single14 = normalized4.z
		magnitude = single13
		ulong local39 = 0
		single13 = single12
		single2 = single11
		single13 = single14
		magnitude = single13
		single13 = single2

		UnityEngine.Gizmos.DrawLine()
		single13 = single12
		single2 = single11
		magnitude = single13
		single13 = single2
		magnitude = single9
		single13 = single2

		UnityEngine.Gizmos.DrawLine()
		single13 = single12
		single2 = single11
		single13 = single2
		magnitude = single9
		magnitude = single13
		single13 = single2

		UnityEngine.Gizmos.DrawLine()
		single13 = single12
		single2 = single11
		magnitude = single9
		single13 = single2
		magnitude = single13
		single13 = single2

		UnityEngine.Gizmos.DrawLine()
		System.Int32 1 = 1
		System.Single local44 = single2 / 25
		single11 = local44

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single11
		single2 = single11
		single13 = magnitude
		single13 = single12
		System.Single local47 = single5 / 25
		single11 = local47

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single11
		single13 = magnitude
		single13 = single12
		magnitude = single11
		single13 = single2

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)
		single11 = local44

		UnityEngine.Vector3 vector35 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single11
		single2 = single11
		single2 = magnitude
		single2 = single12
		single11 = local47

		UnityEngine.Vector3 vector36 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single11
		single2 = magnitude
		single2 = single12
		magnitude = single11

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)
		single11 = local44

		UnityEngine.Vector3 vector37 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single11
		single2 = single11
		single2 = magnitude
		single2 = single12
		single11 = local47

		UnityEngine.Vector3 vector38 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single11
		single2 = magnitude
		single2 = single12
		magnitude = single11

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)
		single11 = local44

		UnityEngine.Vector3 vector39 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single11
		single2 = single11
		single2 = magnitude
		single2 = single12
		single11 = local47

		UnityEngine.Vector3 vector310 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single11
		single2 = magnitude
		single2 = single12
		magnitude = single11

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)
		single11 = local44

		UnityEngine.Vector3 vector311 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single13
		single2 = magnitude
		single11 = local47

		UnityEngine.Vector3 vector312 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single13
		single2 = magnitude

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)

		UnityEngine.Vector3 vector313 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single13
		local44 = local47

		UnityEngine.Vector3 vector314 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single13

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)

		UnityEngine.Vector3 vector315 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single13
		local44 = local47

		UnityEngine.Vector3 vector316 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single13

		UnityEngine.Gizmos.DrawLine(local39, local39) //(Vector3 from, Vector3 to)

		UnityEngine.Vector3 vector317 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		single9 = single13
		local44 = local47

		UnityEngine.Vector3 vector318 = UnityEngine.Vector3.Slerp(local39, local39, magnitude) //(Vector3 a, Vector3 b, Single t)
		magnitude = single13
		System.Single single15 = vector318.z

		UnityEngine.Gizmos.DrawLine()
		 += 1

		UnityEngine.Gizmos.set_color()



	Generated Pseudocode:

	Declaring Type: DebugExtension
	static System.Void DrawCapsule(UnityEngine.Vector3 start, UnityEngine.Vector3 end, System.Single radius)


