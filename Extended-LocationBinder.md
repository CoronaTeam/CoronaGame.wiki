public class LocationBinder extends android.os.Binder {
        public LocationService getService() {
            return LocationService.this;
        }

        public boolean hasGpsPermissions() {
            return broker.hasPermissions(GPS);
        }

        public void requestGpsPermissions(Activity activity) {
            broker.requestPermissions(activity, LOCATION_PERMISSION_REQUEST);
        }

        public boolean startAggregator() {
            return LocationService.this.startAggregator();
        }

        private void stopAggregator() {
            LocationService.this.stopAggregator();
        }
    }