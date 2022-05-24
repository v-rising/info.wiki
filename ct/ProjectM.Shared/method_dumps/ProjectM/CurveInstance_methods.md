Type: CurveInstance


	Generated Pseudocode:

	Declaring Type: ProjectM.CurveInstance
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveInstance
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash

		ProjectM.CurveData curveData = ProjectM.CurveData.FromAnimationCurve()
		System.Int64 local10 = 7
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.
		  = curveData.

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.CurveData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveInstance
	System.Void .ctor()

		base..ctor()
		return


