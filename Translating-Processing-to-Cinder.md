- Processing PVector : Cinder Vec3f (or Vec2f, Vec2i etc...)

- Processing random() : Cinder Rand::randomFloat() (or Rand::Vec3f)
NOTE: must include cinder/Rand.h
 
- Processing PI variable : Cinder M_PI (or M_2_PI, etc...)

- Processing frameCount : Cinder app::getElapsedFrames()
	
- Processing translate() : Cinder ci::gl::translate()

- Processing rotateX() rotateY() and rotateZ() : Cinder ci::gl::rotate(Vec3f)
	 
- Processing scale() : Cinder ci::gl::scale(Vec3f)

- Processing map() : Cinder ci::lmap<float>(input, in min, in max, out min, out max) 		
NOTE: lmap means "linear mapping", and lmap is a template (thus using <float>)
