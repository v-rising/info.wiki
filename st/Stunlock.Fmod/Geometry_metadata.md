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
		File Offset 0x015DAE60
		Ram Offset 0x1815dba60
		Virtual Method Slot: 65535

	Method: addPolygon:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DA6C0
		Ram Offset 0x1815db2c0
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
		File Offset 0x015DA930
		Ram Offset 0x1815db530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numpolygons
			Type: System.Int32
			Default Value: 
	Method: getMaxPolygons:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DA890
		Ram Offset 0x1815db490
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
		File Offset 0x015DAA90
		Ram Offset 0x1815db690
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
		File Offset 0x015DB0D0
		Ram Offset 0x1815dbcd0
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
		File Offset 0x015DAB30
		Ram Offset 0x1815db730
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
		File Offset 0x015DB010
		Ram Offset 0x1815dbc10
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
		File Offset 0x015DA9C0
		Ram Offset 0x1815db5c0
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
		File Offset 0x015DAF80
		Ram Offset 0x1815dbb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DA7F0
		Ram Offset 0x1815db3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setRotation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DB200
		Ram Offset 0x1815dbe00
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
		File Offset 0x015DAC60
		Ram Offset 0x1815db860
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
		File Offset 0x015DB170
		Ram Offset 0x1815dbd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: getPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DABD0
		Ram Offset 0x1815db7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
	Method: setScale:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DB2A0
		Ram Offset 0x1815dbea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: getScale:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DAD00
		Ram Offset 0x1815db900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scale
			Type: FMOD.VECTOR
			Default Value: 
	Method: save:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DAEE0
		Ram Offset 0x1815dbae0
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
		File Offset 0x015DB330
		Ram Offset 0x1815dbf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DAD90
		Ram Offset 0x1815db990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Geometry_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DA160
		Ram Offset 0x1815dad60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: geometry
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Geometry_AddPolygon:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D9A40
		Ram Offset 0x1815da640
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
		File Offset 0x015D9C70
		Ram Offset 0x1815da870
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
		File Offset 0x015D9BD0
		Ram Offset 0x1815da7d0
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
		File Offset 0x015D9DD0
		Ram Offset 0x1815da9d0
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
		File Offset 0x015DA3D0
		Ram Offset 0x1815dafd0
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
		File Offset 0x015D9E70
		Ram Offset 0x1815daa70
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
		File Offset 0x015DA310
		Ram Offset 0x1815daf10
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
		File Offset 0x015D9D00
		Ram Offset 0x1815da900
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
		File Offset 0x015DA280
		Ram Offset 0x1815dae80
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
		File Offset 0x015D9B30
		Ram Offset 0x1815da730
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
		File Offset 0x015DA500
		Ram Offset 0x1815db100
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
		File Offset 0x015D9FA0
		Ram Offset 0x1815daba0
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
		File Offset 0x015DA470
		Ram Offset 0x1815db070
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
		File Offset 0x015D9F10
		Ram Offset 0x1815dab10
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
		File Offset 0x015DA5A0
		Ram Offset 0x1815db1a0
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
		File Offset 0x015DA040
		Ram Offset 0x1815dac40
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
		File Offset 0x015DA1E0
		Ram Offset 0x1815dade0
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
		File Offset 0x015DA630
		Ram Offset 0x1815db230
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
		File Offset 0x015DA0D0
		Ram Offset 0x1815dacd0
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
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015DAE20
		Ram Offset 0x1815dba20
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015DA7B0
		Ram Offset 0x1815db3b0
		Virtual Method Slot: 65535
