Type: FMOD.Geometry:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5D80
		Ram Offset 0x182ff6f80
		Virtual Method Slot: 65535

	Method: addPolygon:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF55E0
		Ram Offset 0x182ff67e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: numvertices
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: vertices
			Type: FMOD.VECTOR[]
			Default Value: 
		Parameter 5:
			Name: polygonindex
			Type: System.Int32
			Default Value: 
	Method: getNumPolygons:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5850
		Ram Offset 0x182ff6a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numpolygons
			Type: System.Int32
			Default Value: 
	Method: getMaxPolygons:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF57B0
		Ram Offset 0x182ff69b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxpolygons
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxvertices
			Type: System.Int32
			Default Value: 
	Method: getPolygonNumVertices:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF59B0
		Ram Offset 0x182ff6bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: numvertices
			Type: System.Int32
			Default Value: 
	Method: setPolygonVertex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5FF0
		Ram Offset 0x182ff71f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vertexindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: vertex
			Type: FMOD.VECTOR
			Default Value: 
	Method: getPolygonVertex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5A50
		Ram Offset 0x182ff6c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vertexindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: vertex
			Type: FMOD.VECTOR
			Default Value: 
	Method: setPolygonAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5F30
		Ram Offset 0x182ff7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
	Method: getPolygonAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF58E0
		Ram Offset 0x182ff6ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
	Method: setActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5EA0
		Ram Offset 0x182ff70a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5710
		Ram Offset 0x182ff6910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setRotation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF6120
		Ram Offset 0x182ff7320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forward
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: up
			Type: FMOD.VECTOR
			Default Value: 
	Method: getRotation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5B80
		Ram Offset 0x182ff6d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forward
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: up
			Type: FMOD.VECTOR
			Default Value: 
	Method: setPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF6090
		Ram Offset 0x182ff7290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: getPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5AF0
		Ram Offset 0x182ff6cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: setScale:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF61C0
		Ram Offset 0x182ff73c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: getScale:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5C20
		Ram Offset 0x182ff6e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: save:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5E00
		Ram Offset 0x182ff7000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: datasize
			Type: System.Int32
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF6250
		Ram Offset 0x182ff7450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF5CB0
		Ram Offset 0x182ff6eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Geometry_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5080
		Ram Offset 0x182ff6280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Geometry_AddPolygon:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4960
		Ram Offset 0x182ff5b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: numvertices
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: vertices
			Type: FMOD.VECTOR[]
			Default Value: 
		Parameter 6:
			Name: polygonindex
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Geometry_GetNumPolygons:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4B90
		Ram Offset 0x182ff5d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numpolygons
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Geometry_GetMaxPolygons:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4AF0
		Ram Offset 0x182ff5cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: maxpolygons
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxvertices
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Geometry_GetPolygonNumVertices:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4CF0
		Ram Offset 0x182ff5ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numvertices
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Geometry_SetPolygonVertex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF52F0
		Ram Offset 0x182ff64f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: vertexindex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: vertex
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_GetPolygonVertex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4D90
		Ram Offset 0x182ff5f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: vertexindex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: vertex
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_SetPolygonAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5230
		Ram Offset 0x182ff6430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Geometry_GetPolygonAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4C20
		Ram Offset 0x182ff5e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: doublesided
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Geometry_SetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF51A0
		Ram Offset 0x182ff63a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Geometry_GetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4A50
		Ram Offset 0x182ff5c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Geometry_SetRotation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5420
		Ram Offset 0x182ff6620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: forward
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: up
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_GetRotation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4EC0
		Ram Offset 0x182ff60c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: forward
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: up
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_SetPosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5390
		Ram Offset 0x182ff6590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_GetPosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4E30
		Ram Offset 0x182ff6030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_SetScale:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF54C0
		Ram Offset 0x182ff66c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_GetScale:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4F60
		Ram Offset 0x182ff6160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Geometry_Save:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5100
		Ram Offset 0x182ff6300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: datasize
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Geometry_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF5550
		Ram Offset 0x182ff6750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Geometry_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF4FF0
		Ram Offset 0x182ff61f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FF5D40
		Ram Offset 0x182ff6f40
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FF56D0
		Ram Offset 0x182ff68d0
		Virtual Method Slot: 65535
