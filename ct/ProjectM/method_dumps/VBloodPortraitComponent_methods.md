Type: VBloodPortraitComponent


	Generated Pseudocode:

	Declaring Type: VBloodPortraitComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()
		VBloodPortraitData vBloodPortraitData = new VBloodPortraitData()

		vBloodPortraitData..ctor()
		UnityEngine.Sprite headPortrait = this.HeadPortrait
		vBloodPortraitData.HeadPortrait = headPortrait
		UnityEngine.Sprite fullBodyPortrait = this.FullBodyPortrait
		vBloodPortraitData.FullBodyPortrait = fullBodyPortrait

		System.Int32 guidHash = component.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<VBloodPortraitData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VBloodPortraitComponent
	System.Void .ctor()
		this.HeadCamTranslation.z = local2

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.HeadCamRotationEuler.z = single
		this.HeadUnitTranslation.z = local8
		this.HeadUnitRotationEuler.z = local9

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single2 = one.z
		this.HeadUnitScale.z = single2
		this.BodyCamTranslation.z = local13

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single3 = zero2.z
		this.BodyCamRotationEuler.z = single3
		this.BodyUnitTranslation.z = local18
		this.BodyUnitRotationEuler.z = local19

		UnityEngine.Vector3 one2 = UnityEngine.Vector3.one
		System.Single single4 = one2.z
		this.BodyUnitScale.z = single4

		UnityEngine.Color magenta = UnityEngine.Color.magenta
		this.MaskColor = constant10

		base..ctor()
		return


