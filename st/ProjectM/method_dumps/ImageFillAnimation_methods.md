Type: ImageFillAnimation


	Generated Pseudocode:

	Declaring Type: ImageFillAnimation
	System.Void Start()

		UnityEngine.UI.Image component = base.GetComponent<UnityEngine.UI.Image>()
		this._Image = component
		UnityEngine.UI.Image _Image = this._Image
		ulong local4 = 0

		System.Single single = UnityEngine.Random.Range(local4, 1) //(Single minInclusive, Single maxInclusive)

		_Image.fillAmount = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ImageFillAnimation
	System.Void Update()
		UnityEngine.UI.Image _Image = this._Image
		System.Single m_FillAmount = _Image.m_FillAmount
		ulong local3 = 0
		System.Boolean m_FillClockwise = _Image.m_FillClockwise

		System.Single deltaTime = UnityEngine.Time.deltaTime

		if (m_FillClockwise == False)
		    ulong local7 = 0
		    UnityEngine.UI.Image _Image2 = this._Image
		else
		    UnityEngine.UI.Image _Image3 = this._Image
		    ulong local11 = 0
		endif
        

		_Image3.fillClockwise = local11
		UnityEngine.UI.Image _Image4 = this._Image

		_Image4.fillAmount = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ImageFillAnimation
	System.Void .ctor()
		this.AnimationSpeed = 1

		base..ctor()
		return


