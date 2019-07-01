        override fun onTouchEvent(event: MotionEvent): Boolean {
            if (!isShowing || !isVisible || !mActivated) return false

            Timber.i("onTouchEvent: $event")
            Timber.d("event position: ${event.x}, ${event.y}")

            val r1 = Rect()
            mTextView.getGlobalVisibleRect(r1)
            val containsTouch = r1.contains(event.x.toInt(), event.y.toInt())

            if (mClosePolicy.anywhere()) {
                hide()
            } else if (mClosePolicy.inside() && containsTouch) {
                hide()
            } else if (mClosePolicy.outside() && !containsTouch) {
                hide()
            }

            return mClosePolicy.consume()
}

INSIDE => hides when clicked OUTSIDE the tooltip

OUTSIDE => hides when clicked OUTSIDE the tooltip

CONSUME=> Consume the click on the view, so no click is propagated to the rest of the view.

This has some weird behaviour, because if you set to:

False -> when clicking will pass the touches too on the below items

True -> when you try to touch or do a gesture this will not act to your touches


So ANYWHERE_CONSUME => hide on any touch and no elements below will be touched

INSIDE_NO_CONSUME => hide on click inside BUT the elements below will be clicked too (TOO WEIRD!)
and so on.
