The public interface of the TransformGraph
```c++
        /**Adds a transform from frame @p a to frame @p b.
         * If the frames do not exist, they will be created.
         * If the transform already exists, it will **not** be updated.
         *
         * Causes a TransformAdded event.
         *
         * The inverse transform will be added automatically.
         *
         * @throw TransformAlreadyExistsException if the transformation already exists.*/
        void addTransform(const FrameId& a, const FrameId& b, const Transform& tf);

        /**Updates the value of the transform from @p a to @p b to @p tf
         * and the value of the transform from @p b to @p a to inv(tf).
         * Both frames need to exist beforehand.
         *
         * Causes a TransformUpdated event.
         *
         * @throw UnknownTransformException if the transformation doesn't exist */
        void updateTransform(const FrameId& a, const FrameId& b, const Transform& tf);

        /**Removes the transform between @p a and @p b.
         * If frames are left unconnected after the transform has been removed, they
         * will be removed as well.
         *
         * Causes TransformRemoved event.
         *
         * @throw UnknownTransformException if the transformation doesn't exist */
        void removeTransform(const FrameId& a, const FrameId& b);

        /**@return the transform between a and b.
         * @throw UnknownTransformException if the transformation doesn't exist*/
        const Transform& getTransform(const FrameId& a, const FrameId& b) const;

        /**Searches the tree for the shortest path between frame @p a and @p b.
         * Calculates the transformation from @p a to @p b and returns it. */
        const Transform calcTransform(const FrameId& a, const FrameId& b) const;
```
