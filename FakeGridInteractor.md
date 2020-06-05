static class FakeGridInteractor extends GridFirestoreInteractor {
        private final Map<Location, String> locationData;
        private final Map<String, Integer> meetings;

        public FakeGridInteractor() {
            super();
            this.locationData = new HashMap<>();
            this.meetings = new HashMap<>();
        }

        @Override
        public CompletableFuture<Void> gridWrite(Location location, String time, Carrier carrier) {
            Location genericLoc = newLoc(location.getLongitude(), location.getLatitude());
            genericLoc.setTime(Integer.valueOf(time));
            locationData.put(location, carrier.getUniqueId());
            return CompletableFuture.completedFuture(null);
        }

        public void addMeeting() {
            int previous = meetings.getOrDefault(User.DEFAULT_USERID, 0);
            if (previous == 0) {
                meetings.put(User.DEFAULT_USERID, 1);
            } else {
                meetings.replace(User.DEFAULT_USERID, previous + 1);
            }
        }

        public Integer readDocument(String path, String documentID) {
            return meetings.get(documentID);
        }
    }