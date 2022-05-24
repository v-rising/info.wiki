Type: BloodOrbMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbMapper
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.BottomBarParent bottomBar = _UIDataSystem.UI.BottomBar
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bottomBar, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.BottomBarParent bottomBar2 = _UIDataSystem2.UI.BottomBar
		    ProjectM.BloodOrbComponent bloodOrb = bottomBar2.BloodOrb
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(bloodOrb, local12) //(Object x, Object y)

		    if (boolean2 == False)
		        ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		        ProjectM.UI.BottomBarParent bottomBar3 = _UIDataSystem3.UI.BottomBar
		        ProjectM.BloodOrbComponent bloodOrb2 = bottomBar3.BloodOrb

		        if (this._InitializedUI == local2)
		            ProjectM.UI.BloodPoolTooltip tooltip = bloodOrb2.Tooltip

		            Unity.Entities.EntityManager entityManager = base.EntityManager
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		            tooltip._EntityManager = entityManager
		            tooltip._GameDataSystem = _GameDataSystem
		            tooltip._PrefabCollectionSystem = _PrefabCollectionSystem

		            UnityEngine.GameObject gameObject = tooltip.gameObject

		            UnityEngine.Transform transform = gameObject.transform

		            UnityEngine.Transform parent = transform.parent
		            ulong local29 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(parent, local29) //(Object x, Object y)

		            if (boolean3 != False)

		                UnityEngine.Transform parent2 = transform.parent
		            endif
                    

		            UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		            tooltip._CanvasRect = component

		            UnityEngine.RectTransform rect = tooltip.Rect

		            ProjectM.UI.RectTransformExtensions.SetAnchor()

		            UnityEngine.RectTransform rect2 = tooltip.Rect
		            System.Int32 7 = 7

		            ProjectM.UI.RectTransformExtensions.SetPivot(rect2, 7) //(RectTransform source, PivotPresets preset)
		            this._InitializedUI = True
		        endif
                
		        ulong local43 = 0
		        Unity.Entities.Entity controlledEntity = _UIDataSystem3.LocalUser.ControlledEntity

		        System.Int64 workingSet = System.Environment.WorkingSet

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean4 = this.HasComponent<ProjectM.Blood>(controlledEntity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181CB78FB
                endif
		        ulong local49 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Blood componentData = this.GetComponentData<ProjectM.Blood>(local49) //(Entity entity)
		        System.Single quality = componentData.Quality

		        [instruction error - managed method being called is null]

		        INSN_181CB78FB:
		        System.Single _DelayedBloodValue = this._DelayedBloodValue

		        Unity.Core.TimeData time = base.Time

		        if (_DelayedBloodValue > constant59)
                    goto INSN_181CB7946
                endif
		        System.Single deltaTime = time.DeltaTime
		        System.Single local66 = deltaTime * bloodOrb2.BloodOrbChangeSpeed
		        this._DelayedBloodValue = local66

		        System.Single single = UnityEngine.Mathf.Min()

		        INSN_181CB7946:
		        System.Single deltaTime2 = time.DeltaTime
		        System.Single local69 = deltaTime2 * bloodOrb2.BloodOrbChangeSpeed
		        local66 = _DelayedBloodValue
		        this._DelayedBloodValue = _DelayedBloodValue

		        System.Single single2 = UnityEngine.Mathf.Max()
		        this._DelayedBloodValue = single2
		        UnityEngine.UI.Image bloodFillImage = bloodOrb2.BloodFillImage
		        bloodOrb2.BloodQuality = quality
		        System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials = bloodOrb2.BloodQualityMaterials
		        System.Int64 local73 = 32

		        if (local2 < )
		            ulong local74 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Collections.Generic.List`1<ProjectM.BloodQualityMaterial> bloodQualityMaterials2 = bloodOrb2.BloodQualityMaterials

		            if (single2 < quality)
		                local2 += 1
		                local73 += 16

		                if (bloodQualityMaterials2 == 0)
		                endwhile
                        
		                goto INSN_181CB7A35
                        
		            endif
                    
		            ulong local77 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            local2 += 2
		            local2 += local2
		        else

		            if ( <= 0)
		                ulong local79 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            endif
                    
		            T[] _items = bloodQualityMaterials._items
		            T local81 = _items[0]
		        endif
                

		        bloodFillImage.set_material()
		        UnityEngine.UI.Image bloodFillImage2 = bloodOrb2.BloodFillImage

		        UnityEngine.Material material = bloodFillImage2.material
		        System.Single _DelayedBloodValue2 = this._DelayedBloodValue

		        material.SetFloat("_LiquidLevel", _DelayedBloodValue2) //(String name, Single value)
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry

		        System.Boolean boolean5 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>()

		        if (boolean5 == False)
                    goto INSN_181CB7B15
                endif
		        UnityEngine.UI.Image bloodType = bloodOrb2.BloodQualityParent.BloodType

		        bloodType.set_sprite()

		        INSN_181CB7B15:
		        single2 = quality
		        ulong local93 = 0
		        System.Single local94 =  * 0.75

		        bloodType..ctor(1, local94, local94) //(Single r, Single g, Single b)
		        ProjectM.BloodQualityParent bloodQualityParent = bloodOrb2.BloodQualityParent

		        UnityEngine.GameObject gameObject2 = bloodQualityParent.gameObject

		        if (bloodQualityParent != 0)
                    goto INSN_181CB7B7C
                endif

		        INSN_181CB7B7C:
		          = bloodQualityParent.
		        StunLocalization.LocalizationKey lKey_VBlood = bloodOrb2.LKey_VBlood

		        System.Boolean boolean6 = ProjectM.AssetGuid.op_Inequality()

		        StunShared.UI.UIHelper.SetActive(gameObject2, boolean6) //(GameObject gameObject, Boolean isActive)
		        ProjectM.BloodQualityParent bloodQualityParent2 = bloodOrb2.BloodQualityParent

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat(string, "%") //(String str0, String str1)

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create(string, "value") //(String key, String value)
		        System.String format = localizedKeyValue.FloatValue.Format

		        bloodQualityParent2.SetKeyValue()
		        ProjectM.BloodQualityParent bloodQualityParent3 = bloodOrb2.BloodQualityParent

		        bloodQualityParent3.SetColor()
		        System.Single local118 =  * 0.4
		        local94 = local118
		        local94 = local118

		        bloodQualityParent3..ctor(1, local94, local94) //(Single r, Single g, Single b)
		        UnityEngine.UI.Image bloodFillAnimation = bloodOrb2.BloodFillAnimation
		        ulong local120 = 0

		        UnityEngine.GameObject gameObject3 = bloodFillAnimation.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject3, local120) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.Image bloodFillAnimation2 = bloodOrb2.BloodFillAnimation

		        bloodFillAnimation2.set_color()

		        if (bloodOrb2.IsHovered == local93)
                    goto INSN_181CB80B7
                endif
		        System.Int32 1 = 1
		        StunLocalization.LocalizationKey lKey_BloodValue = bloodOrb2.LKey_BloodValue
		        StunLocalization.LocalizedKeyValue[] local126 = new StunLocalization.LocalizedKeyValue[0]
		        System.Single local127 =  * 10
		        System.Int64 local129 = 1

		        System.String string3 = CachedStrings.DecimalN1(local127, local129) //(Single value, Boolean cacheIfMissing)

		        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		        local126[0] = constant112
		        local126[0] = local134
		        local126[0] = local135
		        System.Type _ValueType = localizedKeyValue2._ValueType
		        local126[0] = _ValueType

		        System.Boolean boolean7 = .Set(lKey_BloodValue, local126) //(LocalizationKey key, LocalizedKeyValue[] values)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        ulong local141 = 0

		        ..ctor(controlledEntity) //(T value)
		        ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		        System.Nullable`1<ProjectM.UI.BloodBuffInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodBuffInfo()
		          = nullable.
		          = nullable.

		        if (nullable == 0)
                    goto INSN_181CB80B7
                endif

		        T value = _GameDataSystem3.Value
		          = .
		        StunLocalization.LocalizationKey lKey_VBlood2 = bloodOrb2.LKey_VBlood

		        System.Boolean boolean8 = ProjectM.AssetGuid.op_Equality()

		        if (boolean8 == False)
                    goto INSN_181CB7F08
                endif

		        T value2 = .Value
		          = .

		        ..ctor()

		        INSN_181CB7F08:
		        ProjectM.UI.BloodPoolTooltip tooltip2 = bloodOrb2.Tooltip
		        UnityEngine.RectTransform _Rect = bloodOrb2._Rect
		        ulong local155 = 0

		        System.Boolean boolean9 = UnityEngine.Object.op_Equality(_Rect, local155) //(Object x, Object y)

		        if (boolean9 == False)
                    goto INSN_181CB7FA8
                endif
		        UnityEngine.UI.Image bloodFillImage3 = bloodOrb2.BloodFillImage

		        UnityEngine.RectTransform component2 = bloodFillImage3.GetComponent<UnityEngine.RectTransform>()
		        bloodOrb2._Rect = component2

		        INSN_181CB7FA8:
		        UnityEngine.RectTransform _Rect2 = bloodOrb2._Rect

		        UnityEngine.Vector3 position = .position
		        System.Single single3 = position.z

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		        ulong local165 = 0
		        System.Single single4 = up.z

		        System.Int32 height = UnityEngine.Screen.height
		        System.UInt64 local169 = (System.UInt64) height / 20
		        local169 += local169

		        T value3 = height.Value
		          = .

		        System.Boolean boolean10 = tooltip2.SetTooltip()

		        if (boolean10 != False)
                    goto INSN_181CB80D4
                endif

		        INSN_181CB80B7:
		        ProjectM.UI.BloodPoolTooltip tooltip3 = bloodOrb2.Tooltip

		        UnityEngine.GameObject gameObject4 = tooltip3.gameObject
		        ulong local177 = 0

		        StunShared.UI.UIHelper.SetActive(gameObject4, local177) //(GameObject gameObject, Boolean isActive)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodOrbMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


