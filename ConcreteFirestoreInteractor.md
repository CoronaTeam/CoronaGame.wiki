       Task<DocumentSnapshot> task = documentReference.get();
        while (!task.isComplete()) {}
        return taskToFuture(task)
                .thenApply(
                        doc -> {
                            if (doc.exists()) {
                                return doc.getData();
                            } else {
                                // Document does not exist
                                return Collections.emptyMap();
                            }
                        });