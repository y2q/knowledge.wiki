<pre>
@Autowired
    private RedisTemplate redisTemplate;

    /**
     * 获取定时处理过期消息的锁，锁的过期时间是4分钟（240s）
     * */
    private boolean getLock(){
        try {
            Object result = redisTemplate.execute((RedisCallback<String>) (conn -> ((JedisCommands) conn.getNativeConnection())
                    //240s过期时间
                    .set(CachedKey.PROCESS_EXPIRE_MESSAGE_LOCK_KEY,"1","NX","EX",240)));
            if ("OK".equals(result)){
                return true;
            }
        }catch (Exception e){
            log.error(e.getMessage());
        }
        return false;
    }

    /**
     * 定时处理过期消息，周期为5分钟（300s）
     * */
    @Scheduled(initialDelay = 300000, fixedDelay = 300000)
    public void processExpireMessage(){
        if (!getLock()){
            //防止多实例同时执行该操作
            return;
        }
        long currentTimestamp = System.currentTimeMillis();
        List<Message> list = messageRepository.findAllByStateAndExpirationTimeBefore(Message.State.ONLINE,currentTimestamp);
        list = list.parallelStream().peek(message -> message.setState(Message.State.OFFLINE)).collect(Collectors.toList());
        messageRepository.save(list);
    }
</pre>