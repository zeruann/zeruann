```aura width=860 height=430
<div style={{
  width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
  fontFamily: 'Inter', overflow: 'hidden', borderRadius: 20,
  backgroundImage: 'linear-gradient(135deg, #FFF7FA 0%, #FBDDEB 55%, #E6DCFA 100%)',
  border: '2px solid #F8C8DC'
}}>
  <div style={{
    display: 'flex', alignItems: 'center', justifyContent: 'space-between',
    width: '100%', padding: '12px 20px',
    backgroundColor: 'rgba(255, 255, 255, 0.55)',
    borderBottom: '2px solid #F8C8DC'
  }}>
    <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#FF9FC4' }} />
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#FFD1A9' }} />
      <div style={{ display: 'flex', width: 12, height: 12, borderRadius: 6, backgroundColor: '#C9B6F2' }} />
    </div>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 600, color: '#8A6478' }}>
      zeruann@github: ~
    </div>
    <div style={{ display: 'flex', width: 52 }} />
  </div>

  <div style={{
    display: 'flex', flexDirection: 'column', width: '100%', flex: 1,
    padding: '22px 32px', justifyContent: 'space-between'
  }}>
    <div style={{ display: 'flex', alignItems: 'center', gap: 24 }}>
      <div style={{
        width: 84, height: 84, borderRadius: 42,
        backgroundImage: 'linear-gradient(135deg, #FF9FC4, #C9B6F2)',
        display: 'flex', alignItems: 'center', justifyContent: 'center', flexShrink: 0
      }}>
        <img src={github?.user?.avatarUrl ?? 'https://github.com/zeruann.png'} width={76} height={76} style={{ borderRadius: 38 }} />
      </div>

      <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
        <div style={{ display: 'flex', alignItems: 'baseline', gap: 10 }}>
          <div style={{ display: 'flex', fontSize: 32, fontWeight: 800, color: '#5A2A3A', letterSpacing: '-0.8px', lineHeight: 1 }}>
            {github?.user?.name || github?.user?.login || 'zeruann'}
          </div>
          <div style={{ display: 'flex', fontSize: 14, fontWeight: 600, color: '#C2467D' }}>
            @{github?.user?.login || 'zeruann'}
          </div>
        </div>
        <div style={{ display: 'flex', fontSize: 14, color: '#8A6478' }}>
          A student passionate about building things
        </div>
      </div>
    </div>

    <div style={{ display: 'flex', flexDirection: 'column', gap: 8 }}>
      <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, color: '#C2467D', textTransform: 'uppercase', letterSpacing: '0.8px' }}>
        Tech stack
      </div>
      <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8 }}>
        {['React', 'TypeScript', 'JavaScript', 'Node.js', 'MongoDB', 'C#', 'Python', 'Figma', 'HTML', 'CSS'].map(function(t) {
          return (
            <div key={t} style={{ display: 'flex', padding: '6px 14px', borderRadius: 999, backgroundColor: 'rgba(255, 255, 255, 0.78)', border: '1.5px solid #F8C8DC', color: '#5A2A3A', fontSize: 13, fontWeight: 600 }}>{t}</div>
          );
        })}
      </div>
    </div>

    <div style={{ display: 'flex', gap: 24, width: '100%', paddingTop: 12, borderTop: '1.5px solid #F8C8DC' }}>
      <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 6 }}>
        <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, color: '#C2467D', textTransform: 'uppercase', letterSpacing: '0.8px', marginBottom: 2 }}>
          Contact
        </div>
        <div style={{ display: 'flex', gap: 8, fontSize: 13 }}>
          <div style={{ display: 'flex', width: 64, fontWeight: 700, color: '#C2467D' }}>email</div>
          <div style={{ display: 'flex', color: '#5A2A3A' }}>carillo.hazelann14@gmail.com</div>
        </div>
        <div style={{ display: 'flex', gap: 8, fontSize: 13 }}>
          <div style={{ display: 'flex', width: 64, fontWeight: 700, color: '#C2467D' }}>github</div>
          <div style={{ display: 'flex', color: '#5A2A3A' }}>github.com/zeruann</div>
        </div>
      </div>

      <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 6 }}>
        <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, color: '#C2467D', textTransform: 'uppercase', letterSpacing: '0.8px', marginBottom: 2 }}>
          GitHub Stats
        </div>
        <div style={{ display: 'flex', gap: 24, fontSize: 13 }}>
          <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 68, fontWeight: 700, color: '#C2467D' }}>repos</div>
              <div style={{ display: 'flex', color: '#5A2A3A', fontWeight: 600 }}>{github?.stats?.totalRepos ?? 0}</div>
            </div>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 68, fontWeight: 700, color: '#C2467D' }}>stars</div>
              <div style={{ display: 'flex', color: '#5A2A3A', fontWeight: 600 }}>{github?.stats?.totalStars ?? 0}</div>
            </div>
          </div>
          <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 76, fontWeight: 700, color: '#C2467D' }}>commits</div>
              <div style={{ display: 'flex', color: '#5A2A3A', fontWeight: 600 }}>{github?.stats?.totalCommits ?? 0}</div>
            </div>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 76, fontWeight: 700, color: '#C2467D' }}>followers</div>
              <div style={{ display: 'flex', color: '#5A2A3A', fontWeight: 600 }}>{github?.user?.followers ?? 0}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```
