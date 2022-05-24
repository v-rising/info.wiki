Type: MagicaDirectionalWind


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Single get_Main()
		System.Single main = this.main
		return main



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Void set_Main(System.Single value)
		ulong local2 = 0

		System.Single single = UnityEngine.Mathf.Clamp(value, local2, 50) //(Single value, Single min, Single max)
		this.main = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Single get_Turbulence()
		System.Single turbulence = this.turbulence
		return turbulence



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Void set_Turbulence(System.Single value)

		System.Single single = UnityEngine.Mathf.Clamp01(value) //(Single value)
		this.turbulence = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	UnityEngine.Vector3 get_MainDirection()

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 forward = .forward
		System.Single single = forward.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	UnityEngine.Vector3 get_CurrentDirection()

		if (constant1 == 0)
		endif
        

		if (il2cppMethodInfo.Length >= 0)
            goto INSN_181FB49E6
        endif

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 forward = .forward

		INSN_181FB49E6:

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = wind.windDataList

		T item = .Item
		  = .

		[instruction error - managed method being called is null]
		  = .
		this. = item
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	MagicaCloth.ComponentType GetComponentType()
		return 200



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Void CreateWind()

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		System.Single turbulence = this.turbulence
		System.Single main = this.main

		System.Int32 int32 = wind.CreateWind(1, main, turbulence) //(WindType windType, Single main, Single turbulence)
		this.windId = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Void OnUpdate()

		base..ctor()
		System.Single main = this.main
		ulong local3 = 0

		if ( != 0)
		endif
        
		System.Single turbulence = this.turbulence

		if ( != 0)
            goto INSN_181FB4907
        endif

		if (local3 == 0)
            goto INSN_181FB494F
        endif

		INSN_181FB4907:
		this.oldMain = main
		this.oldTurbulence = turbulence

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerWindData wind = instance.Wind
		System.Single turbulence2 = this.turbulence
		System.Single main2 = this.main
		System.Int32 windId = this.windId

		wind.SetParameter(windId, main2, turbulence2) //(Int32 windId, Single main, Single turbulence)

		INSN_181FB494F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaDirectionalWind
	System.Void .ctor()
		this.main = 5
		this.turbulence = 1

		base..ctor()
		return


