Type: Geometry


	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT addPolygon(System.Single directocclusion, System.Single reverbocclusion, System.Boolean doublesided, System.Int32 numvertices, FMOD.VECTOR[] vertices, System.Int32& polygonindex)
		ulong local7 = 0
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getNumPolygons(System.Int32& numpolygons)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getMaxPolygons(System.Int32& maxpolygons, System.Int32& maxvertices)
		. = 10
		. = 29
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getPolygonNumVertices(System.Int32 index, System.Int32& numvertices)
		. = 10
		. = 36
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setPolygonVertex(System.Int32 index, System.Int32 vertexindex, FMOD.VECTOR& vertex)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getPolygonVertex(System.Int32 index, System.Int32 vertexindex, FMOD.VECTOR& vertex)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setPolygonAttributes(System.Int32 index, System.Single directocclusion, System.Single reverbocclusion, System.Boolean doublesided)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getPolygonAttributes(System.Int32 index, System.Single& directocclusion, System.Single& reverbocclusion, System.Boolean& doublesided)
		. = 10
		. = 35
		System.Boolean local11 =  != 0
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setActive(System.Boolean active)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getActive(System.Boolean& active)
		System.Boolean local11 =  != 0
		active.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setRotation(FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getRotation(FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setPosition(FMOD.VECTOR& position)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getPosition(FMOD.VECTOR& position)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setScale(FMOD.VECTOR& scale)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getScale(FMOD.VECTOR& scale)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT save(System.IntPtr data, System.Int32& datasize)
		. = 10
		. = 19
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_Release(System.IntPtr geometry)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_AddPolygon(System.IntPtr geometry, System.Single directocclusion, System.Single reverbocclusion, System.Boolean doublesided, System.Int32 numvertices, FMOD.VECTOR[] vertices, System.Int32& polygonindex)
		ulong local7 = 0
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetNumPolygons(System.IntPtr geometry, System.Int32& numpolygons)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetMaxPolygons(System.IntPtr geometry, System.Int32& maxpolygons, System.Int32& maxvertices)
		. = 10
		. = 29
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetPolygonNumVertices(System.IntPtr geometry, System.Int32 index, System.Int32& numvertices)
		. = 10
		. = 36
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetPolygonVertex(System.IntPtr geometry, System.Int32 index, System.Int32 vertexindex, FMOD.VECTOR& vertex)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetPolygonVertex(System.IntPtr geometry, System.Int32 index, System.Int32 vertexindex, FMOD.VECTOR& vertex)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetPolygonAttributes(System.IntPtr geometry, System.Int32 index, System.Single directocclusion, System.Single reverbocclusion, System.Boolean doublesided)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetPolygonAttributes(System.IntPtr geometry, System.Int32 index, System.Single& directocclusion, System.Single& reverbocclusion, System.Boolean& doublesided)
		. = 10
		. = 35
		System.Boolean local11 =  != 0
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetActive(System.IntPtr geometry, System.Boolean active)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetActive(System.IntPtr geometry, System.Boolean& active)
		System.Boolean local11 =  != 0
		active.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetRotation(System.IntPtr geometry, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetRotation(System.IntPtr geometry, FMOD.VECTOR& forward, FMOD.VECTOR& up)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetPosition(System.IntPtr geometry, FMOD.VECTOR& position)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetPosition(System.IntPtr geometry, FMOD.VECTOR& position)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetScale(System.IntPtr geometry, FMOD.VECTOR& scale)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetScale(System.IntPtr geometry, FMOD.VECTOR& scale)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_Save(System.IntPtr geometry, System.IntPtr data, System.Int32& datasize)
		. = 10
		. = 19
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_SetUserData(System.IntPtr geometry, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	static FMOD.RESULT FMOD5_Geometry_GetUserData(System.IntPtr geometry, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.Geometry
	System.Void clearHandle()
		return
		return


